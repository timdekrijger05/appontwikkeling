# Beste plekken van Sluis

Een WordPress-website over de leukste plekken, winkels en restaurants in Sluis.
Bezoekers kunnen via de **Catalogus** locaties bekijken, zoals het Bizarium, met
informatie over het soort locatie, de toegangsprijs en de bezoekduur.

De site draait lokaal in **Docker** met twee containers: WordPress en een MariaDB-database.

---

## In één oogopslag

| Wat | Waar |
| --- | --- |
| Website | http://localhost:8080 |
| Beheer (inloggen) | http://localhost:8080/wp-admin |
| Catalogus | http://localhost:8080/catalogus/ |
| Voorbeeld detailpagina | http://localhost:8080/locaties/bizarium/ |
| Repository | https://github.com/timdekrijger05/appontwikkeling |

---

## 1. Wat heb je nodig?

- **Docker Desktop** (met Docker Compose), en het moet draaien
- **Git**, om de repository te clonen
- Het bestand **`.env`** met de databasegegevens. Dit staat **niet** in de repository, omdat er wachtwoorden in staan.
- Voor een volledig herstel: de **back-upbestanden** (`database.sql` en `wp-content.zip`), zie stap 5.
- Voor het beheer van de site: een **WordPress-account**. Vraag dat aan de eigenaar van het project.

---

## 2. Hoe zit het project in elkaar?

### De Compose-services

| Service | Image | Wat doet het? | Poort |
| --- | --- | --- | --- |
| `db` | `mariadb:11.4` | De database: bewaart alle teksten, pagina's, locaties en instellingen | intern 3306 |
| `wordpress` | `wordpress:php8.3-apache` | De website zelf (PHP + Apache webserver) | **8080** → 80 |

WordPress praat met de database via `db:3306`. De databasegegevens komen uit `.env`.

### Waar wordt de inhoud bewaard?

| Opslag | Soort | Wat staat erin? |
| --- | --- | --- |
| `db_data` | Docker-volume | De **database**: pagina's, berichten, locaties (catalogus), ACF-velden, snippets uit Code Snippets, gebruikers en instellingen |
| `./wp-content` | Map in dit project (bind mount) | **Bestanden**: thema's, plugins, mu-plugins en geüploade afbeeldingen (`uploads/`) |
| `wp_data` | Docker-volume | De **WordPress-kern** (`/var/www/html`). Die wordt automatisch opnieuw gemaakt als hij ontbreekt. |

**Belangrijk:**
- De **inhoud van de site** (teksten, locaties, prijzen) staat in de **database**, niet in bestanden.
- Afbeeldingen (`wp-content/uploads/`) en de database staan **niet in Git**. Die zitten alleen in een back-up.

### Projectstructuur

```
appontwikkeling/
├── docker-compose.yml   ← beschrijft de twee services en hun opslag
├── .env.example         ← voorbeeld van de instellingen (zonder echte wachtwoorden)
├── .env                 ← echte instellingen (NIET in Git)
├── README.md            ← dit bestand
└── wp-content/          ← thema's, plugins en uploads
```

---

## 3. De site starten (eerste keer)

Voer de commando's uit in **PowerShell** of een andere terminal.

**Stap 1 – Clone de repository**
```powershell
git clone https://github.com/timdekrijger05/appontwikkeling.git
cd appontwikkeling
```

**Stap 2 – Maak het `.env`-bestand**
```powershell
Copy-Item .env.example .env
```
Open `.env` en vul echte wachtwoorden in bij `DB_PASSWORD` en `DB_ROOT_PASSWORD`.

**Stap 3 – Start de containers**
```powershell
docker compose up -d
```
De eerste keer downloadt Docker de images. Dat kan een paar minuten duren.

**Stap 4 – Controleer of alles draait**
```powershell
docker compose ps
```
Je moet twee containers zien met status **Up**: `db` en `wordpress`.

**Stap 5 – Open de site**

Ga naar http://localhost:8080.
- Bij een **lege** installatie start WordPress de installatiewizard.
- Wil je de **echte site met alle inhoud**? Doe dan het herstel uit stap 5 hieronder.

---

## 4. Dagelijks gebruik

| Wat wil je doen? | Commando |
| --- | --- |
| Site starten | `docker compose up -d` |
| Site stoppen (data blijft bewaard) | `docker compose stop` |
| Status bekijken | `docker compose ps` |
| Logboek bekijken bij problemen | `docker compose logs wordpress` |
| Containers opnieuw aanmaken (data blijft bewaard) | `docker compose down` en daarna `docker compose up -d` |

---

## 5. Back-up en herstel

### 5.1 Een back-up maken

Voer dit uit in de projectmap terwijl de containers draaien.

**Stap 1 – Maak een map voor de back-up**
```powershell
New-Item -ItemType Directory -Force backups
```

**Stap 2 – Back-up van de database**
```powershell
docker compose exec db sh -c 'mariadb-dump -u root -p"$MARIADB_ROOT_PASSWORD" "$MARIADB_DATABASE" > /tmp/database.sql'
docker compose cp db:/tmp/database.sql ./backups/database.sql
```

**Stap 3 – Back-up van de bestanden (thema's, plugins, afbeeldingen)**
```powershell
Compress-Archive -Path wp-content -DestinationPath backups\wp-content.zip -Force
```

Je hebt nu twee bestanden in `backups/`:
- `database.sql`: alle inhoud en instellingen
- `wp-content.zip`: alle bestanden

Bewaar deze bestanden ook **buiten** dit project, bijvoorbeeld op een USB-stick of in de cloud. De map `backups/` gaat niet mee in Git.

### 5.2 Herstellen uit een back-up

Gebruik dit als de data weg is (bijvoorbeeld na `docker compose down -v`) of als je de site op een andere pc wilt zetten.

**Stap 1 – Zorg dat de containers draaien**
```powershell
docker compose up -d
```
Wacht ongeveer 20 seconden, zodat de database klaar is.

**Stap 2 – Zet de database terug**
```powershell
docker compose cp ./backups/database.sql db:/tmp/database.sql
docker compose exec db sh -c 'mariadb -u root -p"$MARIADB_ROOT_PASSWORD" "$MARIADB_DATABASE" < /tmp/database.sql'
```

**Stap 3 – Zet de bestanden terug**
```powershell
docker compose stop wordpress
Expand-Archive backups\wp-content.zip -DestinationPath . -Force
docker compose start wordpress
```

**Stap 4 – Controleer het herstel**
1. Open http://localhost:8080. Zie je de homepage "Welkom!"?
2. Open http://localhost:8080/catalogus/. Staan de locaties erin?
3. Open http://localhost:8080/locaties/bizarium/. Zie je de foto, "€ 18" en "60 minuten"?

Als alle drie kloppen, is het herstel gelukt.

### 5.3 Heraanmaak of herstel: wat is het verschil?

| | **Heraanmaak met bestaande volumes** | **Herstel uit een aparte kopie** |
| --- | --- | --- |
| Commando | `docker compose down` + `docker compose up -d` | Stappen uit 5.2 |
| Wat gebeurt er? | De containers worden verwijderd en opnieuw gemaakt. De volumes (`db_data`, `wp_data`) en de map `wp-content` blijven bestaan. | De data wordt teruggezet vanuit de back-upbestanden (`database.sql` + `wp-content.zip`). |
| Wanneer gebruik je het? | Na een wijziging in `docker-compose.yml`, of als een container vastloopt | Als de volumes weg zijn, of op een nieuwe pc |
| Heb je een back-up nodig? | Nee | Ja |

Kort gezegd: bij **heraanmaak** komt de data uit de volumes die er nog zijn. Bij **herstel** komt de data uit een kopie die je apart hebt bewaard.

---

## 6. Let op: deze commando's wissen je data

Gebruik deze **alleen** als je zeker bent en een back-up hebt:

| Commando | Wat gebeurt er? |
| --- | --- |
| `docker compose down -v` | Verwijdert de containers **en de volumes**: de database is weg |
| `docker volume rm ...` | Verwijdert een volume |
| `docker volume prune` / `docker system prune --volumes` | Verwijdert alle ongebruikte volumes |

---

## 7. Toegang en rollen

| Rol | Wat kan die persoon? | Hoe? |
| --- | --- | --- |
| **Bezoeker** | De site bekijken, de catalogus doorzoeken, detailpagina's lezen | Via http://localhost:8080, geen account nodig |
| **Beheerder** | Pagina's, locaties, snippets en instellingen aanpassen | Inloggen via http://localhost:8080/wp-admin |
| **Ontwikkelaar** | De site starten, stoppen, back-up maken en herstellen | Toegang tot de repository, het `.env`-bestand en Docker |

Accounts en wachtwoorden staan **niet** in deze repository. Vraag ze aan de eigenaar van het project.

---

## 8. Problemen oplossen

| Probleem | Oplossing |
| --- | --- |
| http://localhost:8080 laadt niet | Draait Docker Desktop? Controleer met `docker compose ps` of beide containers **Up** zijn. |
| "Error establishing a database connection" | Wacht 20 seconden en probeer opnieuw. Blijft het? Controleer of de gegevens in `.env` kloppen. |
| Wachtwoord in `.env` veranderd, nu werkt het niet meer | MariaDB leest het wachtwoord alleen bij de **eerste** start. Zet het oude wachtwoord terug, of herstel uit een back-up. |
| Poort 8080 is al in gebruik | Verander in `docker-compose.yml` `"8080:80"` naar bijvoorbeeld `"8081:80"` en surf naar http://localhost:8081. |
| Je wijziging is niet zichtbaar | Ververs de pagina met **Ctrl+F5**, zodat de browser geen oude versie toont. |

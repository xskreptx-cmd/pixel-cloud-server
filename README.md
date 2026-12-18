[Deutsch](#deutsch) | [English](#english)

## Deutsch

# Pixel Cloud Server
**Persönlicher mobiler Cloud- und Automatisierungsserver auf einem Smartphone**

Ein Heimserver auf einem **Google Pixel 7** mit **Android 15**. Als Serverumgebung dient **Termux**. Das Projekt wurde mit KI-Unterstützung aufgebaut und läuft auf vorhandener Hardware, ohne einen separaten Server zu kaufen.

```mermaid
flowchart LR
    U[Browser auf anderem Gerät] -->|HTTPS| S[Serveo]
    S -->|SSH Reverse Tunnel| T
    subgraph P[Google Pixel 7 · Android 15 · Termux]
        T[Tunnel mit Wiederverbindung] --> C[Cloud Commander :8000]
        C --> F[(Interner Speicher · USB-HDD exFAT · USB-Sticks)]
        M[usb-monitor.sh] -->|Symlinks| F
        B[Python-Bots]
    end
```

### Funktionen
- **Dateicloud:** Cloud Commander 19.20.4 im Browser (Port 8000), Anmeldung mit Benutzername und Passwort. Hochladen, Herunterladen, Verschieben, Löschen, Ordner anlegen, Textdateien bearbeiten.
- **Speicher:** interner Speicher, externe HDD (ca. 224 GB, exFAT) und USB-Sticks über einen OTG-Hub, eingebunden per Symlinks.
- **Automatische USB-Erkennung:** `usb-monitor.sh` prüft alle 5 Sekunden, fügt neue Laufwerke hinzu und entfernt Links zu getrennten Laufwerken.
- **Zugriff von außen:** Serveo über SSH Reverse Tunnel. Keine eigene Domain, keine Portweiterleitung am Router, keine Client-Software nötig.
- **Python-Bots:** laufen unabhängig vom Dateiserver, jeweils mit eigener Konfiguration, eigenen Logs und eigener Datenbank.

### Zuverlässigkeit und Sicherheit
- Anmeldung bei Cloud Commander mit Benutzername und Passwort
- SSH-Tunnel mit Schlüssel, SSH KeepAlive und automatische Wiederverbindung bei Abbruch
- Autostart nach Neustart über Termux:Boot (`start-server.sh`, `usb-monitor.sh`, `start-bot`)
- `termux-wake-lock` verhindert den Ruhezustand

### Noch nicht umgesetzt
- Automatische Backups
- Automatische Updates
- Eigene Firewall-Konfiguration
- Überwachung von Temperatur und Laufwerkszustand
- Ausweich-Zugang, falls Serveo nicht erreichbar ist

### Technik
Android 15, Termux, Cloud Commander, Bash, Python, SSH Reverse Tunnel, Serveo, Termux:Boot, exFAT

### Ideen für die Weiterentwicklung
1. Überwachung von Speicherplatz, Temperatur und Laufwerken
2. Automatische Sicherungen wichtiger Dateien und Datenbanken
3. Übersichtliche Weboberfläche mit Status-Dashboard
4. Gemeinsame Verwaltung von Dateicloud und Telegram-Bots

**Hinweis:** Zugangsdaten, Schlüssel und die öffentliche Adresse stehen nicht im Repository.

## English

# Pixel Cloud Server
**Personal mobile cloud and automation server running on a smartphone**

A home server on a **Google Pixel 7** with **Android 15**, using **Termux** as the server environment. Built with AI assistance on existing hardware, without buying a separate server.

```mermaid
flowchart LR
    U[Browser on another device] -->|HTTPS| S[Serveo]
    S -->|SSH reverse tunnel| T
    subgraph P[Google Pixel 7 · Android 15 · Termux]
        T[Tunnel with auto-reconnect] --> C[Cloud Commander :8000]
        C --> F[(Internal storage · USB HDD exFAT · USB sticks)]
        M[usb-monitor.sh] -->|symlinks| F
        B[Python bots]
    end
```

### Features
- **File cloud:** Cloud Commander 19.20.4 in the browser (port 8000), username and password login. Upload, download, move, delete, create folders, edit text files.
- **Storage:** internal storage, an external HDD (about 224 GB, exFAT) and USB sticks via an OTG hub, linked in with symlinks.
- **Automatic USB detection:** `usb-monitor.sh` checks every 5 seconds, adds new drives and removes links to unplugged ones.
- **Remote access:** Serveo over an SSH reverse tunnel. No own domain, no router port forwarding, no client software needed.
- **Python bots:** run independently from the file server, each with its own config, logs and database.

### Reliability and security
- Cloud Commander login with username and password
- Key-based SSH tunnel, SSH KeepAlive and automatic reconnect loop
- Autostart after reboot via Termux:Boot (`start-server.sh`, `usb-monitor.sh`, `start-bot`)
- `termux-wake-lock` prevents the device from sleeping

### Not implemented yet
- Automatic backups
- Automatic updates
- Dedicated firewall configuration
- Temperature and drive health monitoring
- Fallback access if Serveo is unavailable

### Tech stack
Android 15, Termux, Cloud Commander, Bash, Python, SSH reverse tunnel, Serveo, Termux:Boot, exFAT

### Roadmap
1. Monitoring of free space, temperature and drive health
2. Automatic backups of important files and databases
3. A friendlier web interface with a status dashboard
4. One control panel for the file cloud and the Telegram bots

**Note:** Credentials, keys and the public address are not stored in this repository.

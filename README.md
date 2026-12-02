[README.md](https://github.com/user-attachments/files/35729655/README.md)
# 🇸🇪 Fit in... Schwedisch – interaktive Übungen

Begleit-App zum Selbstlernlehrgang **„Fit in... Schwedisch“** (40 Lektionen, A1 → C2) von Ulrich Schmalz.
Jede Lektion im PDF hat einen QR-Code, der direkt zur passenden Übungsseite führt.

**Live:** https://ulrichschmalz-cloud.github.io/fit-in-schwedisch/

## Was die App bietet

| Modul | Inhalt |
|---|---|
| 🃏 **Ordkort** | Wortkarten zum Umdrehen, mit Sprachausgabe |
| 🎯 **Quiz** | 8 Multiple-Choice-Fragen pro Lektion (Schwedisch → Deutsch) |
| ✍️ **Skriv** | alle Übungen der Lektion mit Sofortkontrolle und å/ä/ö-Tasten |
| 🧩 **Meningsbygge** | Satzbau-Puzzle (V2-Regel, BIFF …) |
| 🎧 **Diktat** | Hördiktat im niveaugerechten Tempo, mit 🐢-Langsamtaste |
| 🏛️ **Kultur** | Kulturtext, Link zum Original-Video/-Audio und Kultur-Challenge |
| 📝 **Klausuren** | Hörteile der Übungs-, Zwischen- und Abschlussklausur (begrenzte Abspielzahl) |

Motivation: XP-Punkte, Serien (🔥), Sterne pro Lektion und Kronen 👑 für vollständig bearbeitete Lektionen. Der Fortschritt wird nur lokal im Browser gespeichert (kein Login, keine Datenübertragung).

## Sprachausgabe und Tempo

Die App nutzt die **schwedischen Stimmen des Geräts** (Web Speech API). Das Grundtempo steigt mit dem Niveau:

| Niveau | A1 | A2 | B1 | B2 | C1 | C2 |
|---|---|---|---|---|---|---|
| Sprechtempo | 0,72 | 0,80 | 0,88 | 0,95 | 1,00 | 1,05 |

Auf der Startseite lassen sich Stimme und Tempo anpassen. Am natürlichsten klingen die „Natural/Online“-Stimmen in **Microsoft Edge** und „Google svenska“ in **Chrome**. Fehlt eine schwedische Stimme, kann sie in den Systemeinstellungen nachinstalliert werden.
Für echte Muttersprachler-Stimmen verlinkt jede Lektion zusätzlich Originalbeiträge (SVT, Sveriges Radio, UR, Yle u. a.).

## Veröffentlichen mit GitHub Pages

1. Repository `fit-in-schwedisch` im Konto `ulrichschmalz-cloud` anlegen (öffentlich).
2. `index.html`, `README.md` und `.nojekyll` hochladen (Hauptverzeichnis, Branch `main`).
3. *Settings → Pages → Build and deployment*: Source **Deploy from a branch**, Branch **main / (root)** → *Save*.
4. Nach 1–2 Minuten ist die App unter der obigen Adresse erreichbar – die QR-Codes im PDF zeigen genau dorthin.

Direktlinks: `#L01` … `#L40` (Lektion), `#L07-diktat` (Modul), `#UK`, `#ZK`, `#AK` (Hörteile der Klausuren).

## Technik

Eine einzige, eigenständige HTML-Datei ohne externe Abhängigkeiten. Funktioniert offline, sobald sie geladen ist, auf Smartphone, Tablet und PC.

---
© Ulrich Schmalz · Lehrgang „Fit in...“

# medien
Medien für Villa Palmera Stories (öffentlich über GitHub Pages).

- `stories/` – fertige Story-Videos, `stories/fertig.json` = Liste für den Worker „meta“
- `scripts/story.py` + `.github/workflows/story.yml` – baut 3× täglich automatisch eine Story zum neuesten Instagram-Beitrag ohne Story
- `musik.json` – Musik aus Google Drive › Bildspeicher V+V › Musik (Pixabay, ohne Content ID)
- `reels/` – fertige Reels und Videos für Beiträge
- `geplant.json` – Veröffentlichungen zur festen Uhrzeit. Der Worker „meta“ (ab v1.3.0) prüft alle 15 Minuten und veröffentlicht fällige Einträge einmal auf IG/FB, meldet per Mail an tl@syltiges.de und als Notiz in der Aufgabenliste. Nur Einträge mit Feld `freigabe` (OK von Tobias) werden veröffentlicht. Beispiel:

```json
[{"id": "2026-10-20-tisch", "titel": "Ein Tisch für acht", "zeit": "2026-10-20T12:00:00+02:00",
  "art": "reel", "ziel": "beide", "video": "reels/2026-10-20-tisch.mp4",
  "text": "Abends sitzen alle an einem Tisch. …", "freigabe": "Tobias 15.10.2026 14:00", "aufgabe": "vv-123"}]
```
`art`: beitrag | reel | story · `ziel`: ig | fb | beide · Medien: `video` oder `bilder` (Liste), Pfad im Repo oder https-URL.

## Regel Story-Aufbau (Tobias, 22.10.2026)
Gilt für `scripts/story.py` und alle von Hand gebauten Stories:
- Format 1080 × 1920 (9:16), eigene Story-Fassung, nie das Feed-Bild einfach teilen.
- Sicherheitszonen frei lassen: oben 250 px (Profilbild, Balken), unten 340 px (Name, Antwortfeld), seitlich 80 px.
- Inhalt mittig, das Wichtige im mittleren Bereich von ca. 1080 × 1350, damit es auch in der Facebook-Vorschaukachel zu sehen ist.
- Nur eine Textebene. Keine Überschrift oder „NEU IM FEED“ über einer Grafik, die schon Text hat. Nichts überlagern.
- Bild vollständig zeigen (kein Zoom, der Ränder abschneidet). Kein Bild-Fade-in bei Sekunde 0 (sonst ist die Vorschau schwarz).
- Handle oder Website nicht an den Rand schreiben; Links nur als Link-Sticker.
- Neue Story-Varianten vorher als Vorschau mit eingezeichneten Zonen prüfen.

## Reels als Story (Tobias, 01.01.2027)
- Zu einem Reel nimmt `scripts/story.py` immer das echte Video mit Originalton, bildfüllend, höchstens 59 s. Nie nur das Vorschaubild.
- Ein schwarzer Anfang wird abgeschnitten; beginnt das Ergebnis trotzdem schwarz, wird keine Story gebaut.
- Fehlt die Video-Adresse, gibt es keine Story statt eines Standbilds.

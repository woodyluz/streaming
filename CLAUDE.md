# Hinweise für Claude

## Mobile-Layout: nie seitlich scrollbar

Das Tool wird oft auf dem iPhone genutzt. Keine Seite darf breiter als der Bildschirm sein.

- Jede neue oder geänderte Ansicht auf 375 px Breite prüfen: `document.documentElement.scrollWidth` darf nicht grösser als `innerWidth` sein.
- Reihen mit Suchfeld, Filtern oder Knöpfen umbrechen lassen (`flex-wrap`). Feste Breiten nur ab einer Desktop-Breite, auf dem Handy volle Breite.
- Flex-Kinder, die den Hauptinhalt tragen, bekommen `min-width: 0`.
- Breite Tabellen, Kalender und Leisten scrollen nur in ihrem eigenen Rahmen (`overflow-x: auto`).
- Das Sicherheitsnetz `overflow-x: clip` auf `body` (bzw. `html, body`) nicht entfernen.

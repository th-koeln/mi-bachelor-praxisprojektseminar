---
nachname: Teymoori
vorname: Artin
datum: 2026-12-16
uhrzeit: 11-30
raum: 3.217
betreuer: hvn
thema: "Den Code verstehen, den die KI gebaut hat: AppXray für vibe-codierte Web-Apps"
kooperationspartner: TH Köln
teaserimage: teymoori-artin-teaserimage.png
stichworte: Vibe-Coding, KI-Programmierassistenten, Webanwendungen, Nachvollziehbarkeit, Code-Analyse, Overlay
quelle-bildrechte-teaser: Artin Teymoori, selbst erstellt
---

## Abstract

Mit KI-Programmierassistenten entsteht eine lauffähige Web-App in kurzer Zeit. Wer so arbeitet, kennt das Ergebnis aber oft nur von außen: Welche Bibliotheken beteiligt sind, wo die Daten liegen und welche Stelle im Code ein Formular verarbeitet, bleibt unklar. Eine randomisierte Studie von Shen und Tamkin (2026) mit 52 Teilnehmenden stützt diese Beobachtung: Beim Erlernen einer neuen Programmbibliothek schnitt die Gruppe mit KI-Unterstützung im Wissenstest schlechter ab.

Das Praxisprojekt geht der Frage nach, wie sich ein projektspezifischer, interaktiver Lernbegleiter konzipieren und prototypisch umsetzen lässt, der vorhandene KI-Programmierassistenten zur Aufbereitung technischer Zusammenhänge von Webanwendungen nutzt.

Ergebnis ist AppXray, ein Overlay auf der laufenden App. Die Analyse übernimmt der Agent, mit dem ohnehin gearbeitet wird, etwa Gemini CLI, Claude Code, Codex oder Cursor. Sie läuft in zwei Stufen: Zuerst listet der Agent alle Seiten der App im Chat auf, danach untersucht er die ausgewählten Seiten Element für Element. Jede Aussage muss Datei und Zeile nennen, ein Validator gleicht sie deterministisch mit dem Code ab. Angezeigt wird nur, was diese Prüfung besteht, gekennzeichnet mit „KI, geprüft“. Ohne Analyse greift eine statische Erkennung. Das Overlay gliedert die Ergebnisse in Ablauf, Technologien, Architektur und Befunde. Linsen markieren Komponenten, Datenquellen und sicherheitsrelevante Stellen direkt auf der Seite. Statt Quizfragen erklärt jeder Befund in einem Satz, was er für die eigene App bedeutet.

Erprobt wurde der Prototyp am Open-Source-CMS Burdy und an der Express-Anwendung FullStackContra. Bei Burdy deckte ein erster Realtest drei Lücken auf. Nach der Überarbeitung wurden alle 18 Datenbanktabellen erkannt, deckungsgleich mit der SQLite-Datei. Eine Nutzerstudie steht noch aus.

Der Vortrag zeigt den Weg vom Klick-Erklärer zu AppXray und die Grenzen der Prüfung. Als nächster Schritt ist ein Chat im Overlay geplant, über den sich Rückfragen zu einem markierten Element direkt an den eigenen KI-Agenten stellen lassen.

## Weiterführende Themen

* Nutzerstudie mit Vibe-Codern: Verändert ein Werkzeug wie AppXray das Verständnis der eigenen App messbar?
* Übertragung auf weitere Stacks wie Next.js oder Python/Flask und die Frage, wo die Belegbarkeit über Datei und Zeile an ihre Grenzen stößt


# The Twitter Effect

# Projektbeschreibung

## Projektdefinition
Soziale Medien werden oft als Mittel zur Meinungsäußerung genutzt. Ob durch einen Post auf Facebook, eine Story auf Instagram oder einen Tweet auf Twitter, Menschen wollen ihre Meinung zu Themen und Dingen teilen und ausdrücken. Die Analyse von Social-Media-Daten gewinnt daher insbesondere in den Sozial-, Kultur- und Politikwissenschaften zunehmend an Bedeutung, da sie zur Reflexion der öffentlichen Meinung genutzt werden kann. Gerade vor anstehenden Wahlen sind Beiträge auf Social-Media-Plattformen von besonderem Interesse, da sie die öffentliche Meinung eines bestimmten Personenkreises wiedergeben. Jedoch ist die genaue Vorhersage von Wahlergebnissen hauptsächlich der Fokus von Politikwissenschaften, wobei große Unternehmen mit politischen Parteien zusammenarbeiten, um Wahlen erforgreich vorhersagen zu können.
Das Twitter-Effect Projekt zielt darauf ab, die Lücke zwischen Politikissenschaften und digitalen Geisteswissenschaften zu schließen. Dabei steht die Vorhersage von Wahlergebnissen der Österreichischen Präsidentschaftswahlen mittels der Social Media Platform Twitter im Mittelpunkt der Untersuchung. Da dieses Thema, zumindest aus methodologischer Sicht, primär ein ökonomisches Thema ist und außerhalb des Rahmens der Digital Humanities liegt, wird im diesem Projekt untersucht, inwieweit Methoden aus den digitalen Geisteswissenschaften eingesetzt werden können, um Wahlergebnisse vorherzusagen. Dabei werden Aussagen auf Twitter untersucht und mit Daten, die von Cambridge Analytics zur Verfügung gestellt wurden, verglichen. 

## Projektziele
Das Hauptziel unseres Projekts ist es zu analysieren, wie Methoden der Digitalen Geisteswissenschaften eingesetzt werden können, um Wahlergebnisse der österreichischen Präsidentschaftswahlen 2016 und 2022 vorherzusagen, und wie weit uns diese Methoden tatsächlich bringen können.
Neben den Zielen lassen sich folgende Forschungsfragen formulieren:
* Können Methoden aus den digitalen Geisteswissenschaften die Ergebnisse der österreichischen Bundespräsidentschaftswahl genau vorhersagen?
* Welche Methoden ist am besten geeignet, um den Wahlausgang zu prognostizieren?
* Wo liegen die Grenzen der einzelnen Methoden?

## Projektorganisation
Das Projekt wird grundsätzlich in kleinere Teilprojekte unterteilt, wobei sich die Teammitglieder unter Leitung der Projektmanagerin selbst organisieren. Die Kommunikation innerhalb des Projektteams basiert hauptsächlich auf Präsenz-Meetings (wenn nicht möglich Online auf Zoom) und Kommunikation mittels der Platform Matrix. Für die Organisation des Projekts wird Github benutzt. 

## Situationsanalyse

## Definition der Rollen des Projektteams
_Karl-Franzens-Universität Graz, Institut Zentrum für Informationsmodellierung_
* Sarah Schöngruber: Project Manager
* Theresa Csuk: Data Scientist
* Viktoria Köhnlein: Web-Development
* Ines Lesjak: Political Sociologist

## Kontakte, externe Akteure

## Wissenschaftlicher Mehrwert & Zielgruppen
Das Projekt leistet einen wesentlichen Beitrag zur Digital-Humanities-Forschung. Das Projekt wird die Genauigkeit und Effizienz digital-geisteswissenschaftlicher Methoden untersuchen, um Fragen aus dem Bereich von Politikwissenschaften zu beantworten. Das Projekt zielt ebenfalls auf die Aspekte der Wiederverwendbarkeit und Open-Source ab, damit die Untersuchungen und Algorithmen, die innerhalb des Projektes geführt und entwickelt werden auch anderen Forscher*innen zur Beantwortung ihrer eigenen Forschungsfragen zur Verfügung stehen.

# Working Packages
In diesem Abschnitt werden die einzelnen Working Packages (Teilprojekte) definiert und beschrieben.

## WP 0: Projektvorbereitung
Diese Phase dient der Projekt- und Gruppenorganisation. Hier werden die Hauptaspekte und Ziele des Projektes konkretisiert, sowie Arbeitsschritte, Aufgaben und Methoden innerhalb des Projektteams besprochen. Ebenfalls werden in dieser Phase Kommunikationstools festgelegt.

## WP 1: Administration
In diesem Working Package wird die Finanzierung über die ganze Dauer des Projektes besprochen und festgelegt. Außerdem wird die Organisation und Kontrolle des Projektteams besprochen und festgelegt, wann und in welchen Abständen Treffen der Teammitglieder stattfinden werden und wo Projektdaten gespeichert werden.

## WP 2: Datenakquise Cambridge Analytics
In diesem Working Package werden Daten von Cambridge Analytics ausgewertet. Dabei handelt es sich um Daten über die österreichischen Präsidentschaftswahlen aus den Jahren 2016 und 2022. Die Daten wurden direkt von Cambridge Analytics erworben.

## WP 3: Datenakquise DH-Methoden
In dieser Phase erfolgt die Datenakquise. Zuerst wird die Datenakquise im Kontext von Twitter besprochen, mit Fokus auf mögliche Probleme. Danach folgt das Twitter Scraping mittels des Python-Packages Snscrape. Die rohen Daten, die gewonnen wurden, werden bereinigt und gespeichert. 

## WP 4: Analyse
In diesem Working Package wird die Analyse der gewonnenen Daten durchgeführt, mit dem Fokus auf DH-Methoden. Die Daten werden mittels Topic Modelling und Sentiment Analyses untersucht und mit den Daten von Cambridge Analytics verglichen. Dabei wird auf die Unterschiede bei den Ergebnissen eingegangen und besprochen welche Methode sich am besten für die Prognose von Wahlergebnissen eignet, bzw. wie weit man mit DH-Methoden kommt. 

## WP 5: Algorithmuserstellung
Hier wird mittels machine learning ein Algorithmus erstellt, der im Zusammenhang mit dem Projektziel der Reusability steht. 

## WP 6: Dissemination & Visualisierung der Ergebnisse
In diesem Working Package werden die Ergebnisse der Analyse mittels DH-Methoden visualisiert (mit Matplotlib). Außerdem wird eine Webseite erstellt, wo die Ergebnisse der Untersuchung und die Visualisierungen dargestellt werden. 

## WP 7: Dissemination des Algorithmus
Bei diesem WP wird ein Repository auf GitHub erstellt und betreuet, mit allen nötigen Informationen über das Projekt und das Algorithmus, das auf GitHub als Jupyter Notebook ebenfalls zur Verfügung gestellt wird.

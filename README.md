# Quran Mechanical Top 100 (Mechanische analyse van Koranletters)

Dit project beschrijft de mechanische ontleding van de 100 meest voorkomende woorden in de **Koran**, op basis van **18 kernletters uit het Arabische schrift van de Koran** en hun gelijkwaardige Koranletters binnen de LOS-werkhypothese. De oorspronkelijke dataset heet "Harflrin-Anlami-Hafif.txt".

Er wordt uitsluitend gewerkt met:
- de 18 bevestigde kernfuncties en de vastgelegde gelijkwaardigheid tussen Koranletters (geen nieuwe betekenissen)
- pure mechanische kettingen (letter → functie)
- geen grammatica, geen interpretatie, geen semantiek

De top‑100 is volgens de projectbeschrijving eerder herberekend met de 18 kernfuncties. De gelijkwaardigheidsgroepen zijn nu in deze README gedocumenteerd; de top‑100 is hiervoor niet opnieuw berekend.

---

## 18 kernletters van de Koran (gestandaardiseerde kernfuncties)

De volgende waarden zijn door de auteur letter voor letter gecontroleerd en bevestigd. Meerdere uitdrukkingen bij één letter zijn bewust behouden.

| Letter | Nederlands (NL) | Türkçe (TR) | English (EN) |
|---|---|---|---|
| ن | verborgen | gizli | hidden |
| ي | omgekeerde / komende | tersi / gelen | reverse / coming |
| ل | voortgang | ilerleme | progress |
| ح | output | çıktı | output |
| ه | toestemming geven | izin vermek | to give permission |
| د | vastleggen / registreren | kaydetmek | to record |
| و | zien | görmek | to see |
| ق | denken | düşünmek | to think |
| ك | voor zichzelf | kendisi için | for oneself |
| ع | intellect | akıl | intellect |
| ص | zijde | taraf | side |
| س | vragen | sormak | to ask |
| ب | willen | istemek | to want |
| ا | het | O | it |
| ف | feiten / het geschrevene | gerçekler / yazılanlar | facts / what is written |
| م | vasthouden | tutmak | to hold |
| ط | druk | baskı | pressure |
| ر | kijken | bakmak | to look |

Deze 18 Koranletters vormen de **mechanische kernbasis** van de woordontledingen. De hieronder genoemde gelijkwaardige Koranletters zijn aanvullende schrifttekens die binnen deze hypothese dezelfde functie delen.

---

## Gelijkwaardige Koranletters (Arabisch schrift)

De volgende **letters uit het Arabische schrift van de Koran** delen binnen deze LOS-werkhypothese dezelfde mechanische letterwaarde. Het zijn afzonderlijke letters, geen identieke schrifttekens. De betekenissen van de 18 kernletters blijven ongewijzigd.

- د = ذ
- ص = ض
- س = ش
- ب = ت = ث
- ط = ظ
- ر = ز
- ع = غ
- ح = خ = ج

---

## Bestandsoverzicht

- `data/top100-words-table.md`  
  → De volledig herberekende top‑100 woorden, volgens pure 18‑letter mechanica.

- `data/Harflerin-Anlami.txt`  
  → De 18 kernletters uit de oorspronkelijke dataset; de gelijkwaardigheidsgroepen staan apart in deze README.

---

## Mechanische Methode

1. Een woord wordt opgesplitst in individuele letters.
2. Elke letter wordt vervangen door zijn **kernfunctie**.
3. De functies worden in volgorde gecombineerd tot een **mechanische ketting**.
4. De ketting vormt de mechanische betekenis van het woord.
5. NL / EN / TR worden toegevoegd voor praktische leesbaarheid.

Voorbeeld:

**علم**
- ع = intellect
- ل = voortgang
- م = vasthouden

→ **intellect → voortgang → vasthouden**
→ NL: weten · EN: know · TR: bilmek

---

## Doel van het project

Dit project maakt de Qur'an **mechanisch leesbaar**:

- geen interpretatie
- geen grammatica
- geen traditionele semitische etymologie
- alleen **letter‑machines**
- volledig reproduceerbaar
- volledig controleerbaar
- volledig consistent

Het resultaat is een **mechanisch woordenboek** dat direct toepasbaar is in UCF‑8, LOS, cognitieve flows en jouw bredere systeemarchitectuur.

---

## Status

Deze README benoemt nu expliciet dat het om **Koranletters** gaat: 18 bevestigde kernletters met NL/TR/EN-betekenissen en 8 gelijkwaardigheidsgroepen van Arabische Koranletters. Geen letterbetekenissen gewijzigd. De top‑100 tabel en datasetbestanden zijn niet gewijzigd of opnieuw berekend.

Author:tosayto

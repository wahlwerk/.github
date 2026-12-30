# wahlwerk

**Electoral and parliamentary systems as rules-as-code.** A law is written as a
protocol of steps, each citing the provision it follows. Running the protocol on the
votes of an election gives the chamber, and the run keeps every state on the way, so
each seat can be followed back to a provision and to the counts it rests on. A reform
is the same law with one step changed, replayed against the same votes.

The engine knows no country. Germany is the first system, and
[we are looking for people](https://github.com/wahlwerk/wahlwerk/blob/main/CONTRIBUTING.md)
who know the law of France, the United Kingdom, Italy, the United States, Canada, the
Netherlands, Spain, the European Parliament or any other system.

## What it is built for

1. **Flexible.** A law is data, a reform is one changed step, and a new system is a
   new folder.
2. **Understandable.** Every concept and every law has a page, and every run can be
   read step by step.
3. **Precise.** Exact arithmetic, ties as results, official results reproduced seat
   for seat.
4. **Guided by the law.** Every step cites its provision, and the order of the steps
   is the order of the law.

## State

The engine is being rebuilt from the ground up since December 2026, with a record of
every state from the tally to the chamber and from the chamber to a decision. The
[plan](https://github.com/wahlwerk/wahlwerk/blob/main/docs/plan.md) says what comes in
which order.

The first engine reproduced these official results seat for seat. The rebuilt one is
held to the same five before any law counts as built.

| Landtag | Law | Seats |
| --- | --- | --- |
| Sachsen-Anhalt 2021 | LWG LSA | 97 (83 raised for Mehrsitze) |
| Sachsen-Anhalt 2026 | LWG LSA | 83 |
| Mecklenburg-Vorpommern 2011 | LKWG M-V | 71 |
| Mecklenburg-Vorpommern 2016 | LKWG M-V | 71 |
| Mecklenburg-Vorpommern 2021 | LKWG M-V | 79 (Überhang and Ausgleich) |

## Repositories

| Repo | What it holds |
| --- | --- |
| [wahlwerk](https://github.com/wahlwerk/wahlwerk) | The package, with a page per concept and per law. |
| [wahlwerk-data](https://github.com/wahlwerk/wahlwerk-data) | Published results as bundles, each with source, licence and checksum. |
| [wahlwerk-execute](https://github.com/wahlwerk/wahlwerk-execute) | Analyses made with the engine, and their figures. |
| [wahlwerk-site](https://github.com/wahlwerk/wahlwerk-site) | The website: concepts explained with elections. |

Not in scope: forecasts, models of voter behaviour, predicting court rulings.

## Licence

Code is GPL-3.0. Election data keeps the licence of its source, recorded in each
bundle.

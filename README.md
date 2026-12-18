# Dragon Ball Fusion World Card CSVs: Every Set Released in CSV Format

Clean, auto-updated CSV checklists for every Dragon Ball Super Fusion World set (**51 sets**, **4,144 cards**).

**Browse the full [Dragon Ball Fusion World Card Database](https://fusionworld.tradingcarddex.com/database)** with high-res card art, 3D card viewer, set statistics, and filters, completely free.

Maintained by **[Trading Card Dex](https://tradingcarddex.com)**: Trading Card Dex (TCD) is a free card database and collection app for 17+ trading card games.

---

## What's Inside

This repository contains CSV files for every Dragon Ball Super Fusion World set. Each set CSV includes four columns:

| Field | Description |
|---|---|
| `Name` | Card name |
| `Number` | Collector / serial number within the set |
| `Rarity` | Official card rarity |
| `URL` | Direct link to the card page on [Trading Card Dex](https://fusionworld.tradingcarddex.com/database) (images, text, variants & market prices) |

Updated automatically every week when new sets release.

---

## Quick Start

### Download a Single Set

```bash
curl -O "https://raw.githubusercontent.com/tradingcarddex/Fusion-World-Card-CSV/main/sets/Fusion-World-Awakened-Pulse.csv"
```

### Use in Google Sheets (No Coding Required)

Paste this formula into any cell to import a set directly into your spreadsheet:

```
=IMPORTDATA("https://raw.githubusercontent.com/tradingcarddex/Fusion-World-Card-CSV/main/sets/Fusion-World-Awakened-Pulse.csv")
```

### Use in Python

```python
import pandas as pd

df = pd.read_csv("https://raw.githubusercontent.com/tradingcarddex/Fusion-World-Card-CSV/main/sets/Fusion-World-Awakened-Pulse.csv")
print(df.head())
```

### Use in JavaScript

```javascript
const response = await fetch("https://raw.githubusercontent.com/tradingcarddex/Fusion-World-Card-CSV/main/sets/Fusion-World-Awakened-Pulse.csv");
const csv = await response.text();
```

---

## Who Uses This

- **Collectors** building personal checklists and tracking their collections
- **Content creators** referencing card data for articles, videos, and guides
- **Data enthusiasts** analyzing rarity distributions and set compositions

---

## About Trading Card Dex

Trading Card Dex (TCD) is a free card database and collection app for 17+ trading card games. The [Dragon Ball Fusion World Card Database](https://fusionworld.tradingcarddex.com/database) covers every Dragon Ball Super Fusion World set with high-res card art, 3D card viewer, rarity, market prices, and full-text search. Track live TCG prices and historical price charts on [Cardlytics](https://cardlytics.app).

### Connect

- 🌐 [Trading Card Dex](https://tradingcarddex.com)
- 🎴 [Dragon Ball Fusion World Card Database](https://fusionworld.tradingcarddex.com/database)
- 📈 [Cardlytics (TCG Prices & History)](https://cardlytics.app)
- 📌 [Pinterest](https://www.pinterest.com/tradingcarddex/)
- 𝕏 [Twitter / X](https://x.com/tradingcard_dex)
- 📘 [Facebook](https://www.facebook.com/tradingcarddex)
- ⚙️ [GitHub](https://github.com/tradingcarddex)
- ▶️ [YouTube](https://www.youtube.com/@tradingcarddex)
- 🔍 [Google](https://share.google/29KhJqD7Ubp6fCCMZ)
- 📄 [Scribd](https://www.scribd.com/user/949762294/Trading-Card-Dex)
- 🔖 [Substack](https://tradingcarddex.substack.com/)

---

# Dragon Ball Fusion World Card CSV Index

**Total: 51 sets (4,144 cards)**

## Sets

| Set Name | Cards | CSV File |
|---|---:|---|
| [Awakened Pulse](https://fusionworld.tradingcarddex.com/sets/awakened-pulse-card-list) | 163 | [`sets/Fusion-World-Awakened-Pulse.csv`](sets/Fusion-World-Awakened-Pulse.csv) |
| [Awakened Pulse Alternate Art Reprints](https://fusionworld.tradingcarddex.com/sets/awakened-pulse-alternate-art-reprints-card-list) | 6 | [`sets/Fusion-World-Awakened-Pulse-Alternate-Art-Reprints.csv`](sets/Fusion-World-Awakened-Pulse-Alternate-Art-Reprints.csv) |
| [Awakened Pulse Pre-Release Cards](https://fusionworld.tradingcarddex.com/sets/awakened-pulse-pre-release-cards-card-list) | 89 | [`sets/Fusion-World-Awakened-Pulse-Pre-Release-Cards.csv`](sets/Fusion-World-Awakened-Pulse-Pre-Release-Cards.csv) |
| [Blazing Aura](https://fusionworld.tradingcarddex.com/sets/blazing-aura-card-list) | 159 | [`sets/Fusion-World-Blazing-Aura.csv`](sets/Fusion-World-Blazing-Aura.csv) |
| [Blazing Aura Alternate Art Reprints](https://fusionworld.tradingcarddex.com/sets/blazing-aura-alternate-art-reprints-card-list) | 4 | [`sets/Fusion-World-Blazing-Aura-Alternate-Art-Reprints.csv`](sets/Fusion-World-Blazing-Aura-Alternate-Art-Reprints.csv) |
| [Blazing Aura Release Event Cards](https://fusionworld.tradingcarddex.com/sets/blazing-aura-release-event-cards-card-list) | 93 | [`sets/Fusion-World-Blazing-Aura-Release-Event-Cards.csv`](sets/Fusion-World-Blazing-Aura-Release-Event-Cards.csv) |
| [Brightness of Hope](https://fusionworld.tradingcarddex.com/sets/brightness-of-hope-card-list) | 162 | [`sets/Fusion-World-Brightness-of-Hope.csv`](sets/Fusion-World-Brightness-of-Hope.csv) |
| [Cross Force](https://fusionworld.tradingcarddex.com/sets/cross-force-card-list) | 162 | [`sets/Fusion-World-Cross-Force.csv`](sets/Fusion-World-Cross-Force.csv) |
| [Cross Force Release Event Cards](https://fusionworld.tradingcarddex.com/sets/cross-force-release-event-cards-card-list) | 75 | [`sets/Fusion-World-Cross-Force-Release-Event-Cards.csv`](sets/Fusion-World-Cross-Force-Release-Event-Cards.csv) |
| [Dual Evolution](https://fusionworld.tradingcarddex.com/sets/dual-evolution-card-list) | 164 | [`sets/Fusion-World-Dual-Evolution.csv`](sets/Fusion-World-Dual-Evolution.csv) |
| [Dual Evolution Release Event Cards](https://fusionworld.tradingcarddex.com/sets/dual-evolution-release-event-cards-card-list) | 75 | [`sets/Fusion-World-Dual-Evolution-Release-Event-Cards.csv`](sets/Fusion-World-Dual-Evolution-Release-Event-Cards.csv) |
| [Fusion World Energy Markers](https://fusionworld.tradingcarddex.com/sets/fusion-world-energy-markers-card-list) | 151 | [`sets/Fusion-World-Fusion-World-Energy-Markers.csv`](sets/Fusion-World-Fusion-World-Energy-Markers.csv) |
| [Fusion World Promotion Cards and Packs](https://fusionworld.tradingcarddex.com/sets/fusion-world-promotion-cards-and-packs-card-list) | 100 | [`sets/Fusion-World-Fusion-World-Promotion-Cards-and-Packs.csv`](sets/Fusion-World-Fusion-World-Promotion-Cards-and-Packs.csv) |
| [Manga Booster 01](https://fusionworld.tradingcarddex.com/sets/manga-booster-01-card-list) | 204 | [`sets/Fusion-World-Manga-Booster-01.csv`](sets/Fusion-World-Manga-Booster-01.csv) |
| [Manga Booster 01 Release Event Cards](https://fusionworld.tradingcarddex.com/sets/manga-booster-01-release-event-cards-card-list) | 69 | [`sets/Fusion-World-Manga-Booster-01-Release-Event-Cards.csv`](sets/Fusion-World-Manga-Booster-01-Release-Event-Cards.csv) |
| [Manga Booster 02](https://fusionworld.tradingcarddex.com/sets/manga-booster-02-card-list) | 29 | [`sets/Fusion-World-Manga-Booster-02.csv`](sets/Fusion-World-Manga-Booster-02.csv) |
| [Manga Booster 02 Release Event Cards](https://fusionworld.tradingcarddex.com/sets/manga-booster-02-release-event-cards-card-list) | 69 | [`sets/Fusion-World-Manga-Booster-02-Release-Event-Cards.csv`](sets/Fusion-World-Manga-Booster-02-Release-Event-Cards.csv) |
| [New Adventure](https://fusionworld.tradingcarddex.com/sets/new-adventure-card-list) | 141 | [`sets/Fusion-World-New-Adventure.csv`](sets/Fusion-World-New-Adventure.csv) |
| [New Adventure Alternate Art Reprints](https://fusionworld.tradingcarddex.com/sets/new-adventure-alternate-art-reprints-card-list) | 1 | [`sets/Fusion-World-New-Adventure-Alternate-Art-Reprints.csv`](sets/Fusion-World-New-Adventure-Alternate-Art-Reprints.csv) |
| [New Adventure Release Event Cards](https://fusionworld.tradingcarddex.com/sets/new-adventure-release-event-cards-card-list) | 72 | [`sets/Fusion-World-New-Adventure-Release-Event-Cards.csv`](sets/Fusion-World-New-Adventure-Release-Event-Cards.csv) |
| [Raging Roar](https://fusionworld.tradingcarddex.com/sets/raging-roar-card-list) | 160 | [`sets/Fusion-World-Raging-Roar.csv`](sets/Fusion-World-Raging-Roar.csv) |
| [Raging Roar Alternate Art Reprints](https://fusionworld.tradingcarddex.com/sets/raging-roar-alternate-art-reprints-card-list) | 8 | [`sets/Fusion-World-Raging-Roar-Alternate-Art-Reprints.csv`](sets/Fusion-World-Raging-Roar-Alternate-Art-Reprints.csv) |
| [Raging Roar Release Event Cards](https://fusionworld.tradingcarddex.com/sets/raging-roar-release-event-cards-card-list) | 92 | [`sets/Fusion-World-Raging-Roar-Release-Event-Cards.csv`](sets/Fusion-World-Raging-Roar-Release-Event-Cards.csv) |
| [Reach the God](https://fusionworld.tradingcarddex.com/sets/reach-the-god-card-list) | 162 | [`sets/Fusion-World-Reach-the-God.csv`](sets/Fusion-World-Reach-the-God.csv) |
| [Rivals Clash](https://fusionworld.tradingcarddex.com/sets/rivals-clash-card-list) | 141 | [`sets/Fusion-World-Rivals-Clash.csv`](sets/Fusion-World-Rivals-Clash.csv) |
| [Rivals Clash Release Event Cards](https://fusionworld.tradingcarddex.com/sets/rivals-clash-release-event-cards-card-list) | 76 | [`sets/Fusion-World-Rivals-Clash-Release-Event-Cards.csv`](sets/Fusion-World-Rivals-Clash-Release-Event-Cards.csv) |
| [Saiyan's Pride](https://fusionworld.tradingcarddex.com/sets/saiyan-s-pride-card-list) | 155 | [`sets/Fusion-World-Saiyans-Pride.csv`](sets/Fusion-World-Saiyans-Pride.csv) |
| [Saiyan's Pride Release Event Cards](https://fusionworld.tradingcarddex.com/sets/saiyan-s-pride-release-event-cards-card-list) | 70 | [`sets/Fusion-World-Saiyans-Pride-Release-Event-Cards.csv`](sets/Fusion-World-Saiyans-Pride-Release-Event-Cards.csv) |
| [Starter Deck 10: Giblet](https://fusionworld.tradingcarddex.com/sets/starter-deck-10-giblet-card-list) | 36 | [`sets/Fusion-World-Starter-Deck-10-Giblet.csv`](sets/Fusion-World-Starter-Deck-10-Giblet.csv) |
| [Starter Deck 1: Son Goku](https://fusionworld.tradingcarddex.com/sets/starter-deck-1-son-goku-card-list) | 23 | [`sets/Fusion-World-Starter-Deck-1-Son-Goku.csv`](sets/Fusion-World-Starter-Deck-1-Son-Goku.csv) |
| [Starter Deck 1: Son Goku Alternate Art Reprints](https://fusionworld.tradingcarddex.com/sets/starter-deck-1-son-goku-alternate-art-reprints-card-list) | 1 | [`sets/Fusion-World-Starter-Deck-1-Son-Goku-Alternate-Art-Reprints.csv`](sets/Fusion-World-Starter-Deck-1-Son-Goku-Alternate-Art-Reprints.csv) |
| [Starter Deck 2: Vegeta](https://fusionworld.tradingcarddex.com/sets/starter-deck-2-vegeta-card-list) | 23 | [`sets/Fusion-World-Starter-Deck-2-Vegeta.csv`](sets/Fusion-World-Starter-Deck-2-Vegeta.csv) |
| [Starter Deck 3: Broly](https://fusionworld.tradingcarddex.com/sets/starter-deck-3-broly-card-list) | 24 | [`sets/Fusion-World-Starter-Deck-3-Broly.csv`](sets/Fusion-World-Starter-Deck-3-Broly.csv) |
| [Starter Deck 3: Broly Alternate Art Reprints](https://fusionworld.tradingcarddex.com/sets/starter-deck-3-broly-alternate-art-reprints-card-list) | 1 | [`sets/Fusion-World-Starter-Deck-3-Broly-Alternate-Art-Reprints.csv`](sets/Fusion-World-Starter-Deck-3-Broly-Alternate-Art-Reprints.csv) |
| [Starter Deck 4: Frieza](https://fusionworld.tradingcarddex.com/sets/starter-deck-4-frieza-card-list) | 23 | [`sets/Fusion-World-Starter-Deck-4-Frieza.csv`](sets/Fusion-World-Starter-Deck-4-Frieza.csv) |
| [Starter Deck 4: Frieza Alternate Art Reprints](https://fusionworld.tradingcarddex.com/sets/starter-deck-4-frieza-alternate-art-reprints-card-list) | 2 | [`sets/Fusion-World-Starter-Deck-4-Frieza-Alternate-Art-Reprints.csv`](sets/Fusion-World-Starter-Deck-4-Frieza-Alternate-Art-Reprints.csv) |
| [Starter Deck 5: Bardock](https://fusionworld.tradingcarddex.com/sets/starter-deck-5-bardock-card-list) | 23 | [`sets/Fusion-World-Starter-Deck-5-Bardock.csv`](sets/Fusion-World-Starter-Deck-5-Bardock.csv) |
| [Starter Deck 5: Bardock Alternate Art Reprints](https://fusionworld.tradingcarddex.com/sets/starter-deck-5-bardock-alternate-art-reprints-card-list) | 2 | [`sets/Fusion-World-Starter-Deck-5-Bardock-Alternate-Art-Reprints.csv`](sets/Fusion-World-Starter-Deck-5-Bardock-Alternate-Art-Reprints.csv) |
| [Starter Deck 6: Son Goku (Mini)](https://fusionworld.tradingcarddex.com/sets/starter-deck-6-son-goku-mini--card-list) | 18 | [`sets/Fusion-World-Starter-Deck-6-Son-Goku-Mini.csv`](sets/Fusion-World-Starter-Deck-6-Son-Goku-Mini.csv) |
| [Starter Deck 7: Vegeta (Mini)](https://fusionworld.tradingcarddex.com/sets/starter-deck-7-vegeta-mini--card-list) | 18 | [`sets/Fusion-World-Starter-Deck-7-Vegeta-Mini.csv`](sets/Fusion-World-Starter-Deck-7-Vegeta-Mini.csv) |
| [Starter Deck 8: Vegeta (Mini) Super Saiyan 3](https://fusionworld.tradingcarddex.com/sets/starter-deck-8-vegeta-mini-super-saiyan-3-card-list) | 23 | [`sets/Fusion-World-Starter-Deck-8-Vegeta-Mini-Super-Saiyan-3.csv`](sets/Fusion-World-Starter-Deck-8-Vegeta-Mini-Super-Saiyan-3.csv) |
| [Starter Deck 9: Shallot](https://fusionworld.tradingcarddex.com/sets/starter-deck-9-shallot-card-list) | 36 | [`sets/Fusion-World-Starter-Deck-9-Shallot.csv`](sets/Fusion-World-Starter-Deck-9-Shallot.csv) |
| [Starter Deck EX: The Beat of Ki](https://fusionworld.tradingcarddex.com/sets/starter-deck-ex-the-beat-of-ki-card-list) | 36 | [`sets/Fusion-World-Starter-Deck-EX-The-Beat-of-Ki.csv`](sets/Fusion-World-Starter-Deck-EX-The-Beat-of-Ki.csv) |
| [Starter Deck EX: The Phase of Evolution](https://fusionworld.tradingcarddex.com/sets/starter-deck-ex-the-phase-of-evolution-card-list) | 36 | [`sets/Fusion-World-Starter-Deck-EX-The-Phase-of-Evolution.csv`](sets/Fusion-World-Starter-Deck-EX-The-Phase-of-Evolution.csv) |
| [Story Booster 01](https://fusionworld.tradingcarddex.com/sets/story-booster-01-card-list) | 148 | [`sets/Fusion-World-Story-Booster-01.csv`](sets/Fusion-World-Story-Booster-01.csv) |
| [Tournament and Championship Promos](https://fusionworld.tradingcarddex.com/sets/tournament-and-championship-promos-card-list) | 352 | [`sets/Fusion-World-Tournament-and-Championship-Promos.csv`](sets/Fusion-World-Tournament-and-Championship-Promos.csv) |
| [Ultra Limit](https://fusionworld.tradingcarddex.com/sets/ultra-limit-card-list) | 155 | [`sets/Fusion-World-Ultra-Limit.csv`](sets/Fusion-World-Ultra-Limit.csv) |
| [Ultra Limit Alternate Art Reprints](https://fusionworld.tradingcarddex.com/sets/ultra-limit-alternate-art-reprints-card-list) | 4 | [`sets/Fusion-World-Ultra-Limit-Alternate-Art-Reprints.csv`](sets/Fusion-World-Ultra-Limit-Alternate-Art-Reprints.csv) |
| [Ultra Limit Release Event Cards](https://fusionworld.tradingcarddex.com/sets/ultra-limit-release-event-cards-card-list) | 82 | [`sets/Fusion-World-Ultra-Limit-Release-Event-Cards.csv`](sets/Fusion-World-Ultra-Limit-Release-Event-Cards.csv) |
| [Wish For Shenron](https://fusionworld.tradingcarddex.com/sets/wish-for-shenron-card-list) | 155 | [`sets/Fusion-World-Wish-For-Shenron.csv`](sets/Fusion-World-Wish-For-Shenron.csv) |
| [Wish For Shenron Release Event Cards](https://fusionworld.tradingcarddex.com/sets/wish-for-shenron-release-event-cards-card-list) | 71 | [`sets/Fusion-World-Wish-For-Shenron-Release-Event-Cards.csv`](sets/Fusion-World-Wish-For-Shenron-Release-Event-Cards.csv) |

---

## License

Licensed under **[CC BY 4.0](LICENSE)** (Creative Commons Attribution 4.0 International).
Free to use in spreadsheets, apps, videos, and commercial projects with attribution to **[Trading Card Dex](https://tradingcarddex.com)**.

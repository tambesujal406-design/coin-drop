<p align="center">
  <img
    src="docs/coin-drop-banner.png"
    alt="Coin Drop - Every expense has a landing place"
    width="100%"
  />
</p>
# 🪙 Coin Drop

### Every expense has a landing place.

An expense tracker where your money doesn't disappear into boring spreadsheets.

Type an expense. Drop the coin. Watch it bounce through a Plinko board and land in the right category.

**[🚀 Try Coin Drop Live](https://tambesujal406-design.github.io/coin-drop/)**

<p align="center">
  <img src="docs/screenshot-desktop.png" width="100%" alt="Coin Drop desktop interface" />
</p>

<p align="center">
  <a href="https://tambesujal406-design.github.io/coin-drop/"><strong>LIVE DEMO ↗</strong></a>
  &nbsp; · &nbsp;
  <a href="#-features">Features</a>
  &nbsp; · &nbsp;
  <a href="#-getting-started">Getting Started</a>
</p>

---

## 🎬 See it in action

<p align="center">
  <img src="docs/demo.gif" width="100%" alt="An expense coin dropping through the Plinko board" />
</p>

## 💡 The idea

Most expense trackers turn your spending into rows and columns.

**Coin Drop turns every expense into a physical-looking experience.**

Instead of simply adding `₹120 – Food`, you type `120 chai with friends`, press **Drop it**, and watch a coin travel through a Plinko board into its category.

Your spending becomes something you can actually see.

## ✨ Features

| Feature | What it does |
|---|---|
| 🪙 One-line quick add | Enter an amount and description in a single line. |
| 🎯 Smart categorization | Keywords like chai, metro, rent and movie help identify the category. |
| 🎲 Plinko board | Coins bounce through pegs before reaching their designated category bins. |
| 🫙 Category jars | Select a jar or board bin to filter transactions. |
| 📊 Six-month overview | Explore stacked monthly spending charts by category. |
| 💰 Budget meter | Track your spending pace with visual indicators. |
| 🧾 Transaction history | View transactions grouped by day, delete entries and undo deletions. |
| 📁 CSV export | Copy your transactions as CSV. |
| 🌍 Multiple currencies | Supports INR, USD, EUR and GBP. |
| 📱 Responsive interface | Designed for phones and desktop screens. |

## 📸 Screenshots

### Desktop experience

<p align="center">
  <img src="docs/screenshot-desktop.png" width="100%" alt="Coin Drop desktop screenshot" />
</p>

### Mobile experience

<p align="center">
  <img src="docs/screenshot-phone-1.png" width="48%" alt="Coin Drop mobile screenshot one" />
  &nbsp;
  <img src="docs/screenshot-phone-2.png" width="48%" alt="Coin Drop mobile screenshot two" />
</p>

## ⚙️ How it works

Coin Drop combines a lightweight expense parser with a canvas-based Plinko visualization.

**1. Add an expense**

Enter an amount followed by its description.

Example:
`120 chai with friends`

**2. Identify the category**

A keyword-based parser identifies the likely category. You can override it using the category chips.

**3. Drop the coin**

The application creates a coin and animates its journey through the Plinko board.

**4. Land in the correct bin**

The coin takes a randomized path while remaining constrained to finish in its assigned category.

**5. Explore your spending**

Use category jars, transaction history and the six-month chart to understand where your money goes.

## 🛠️ Built with

| Technology | Purpose |
|---|---|
| HTML5 | Application structure |
| CSS3 | Interface and animations |
| Vanilla JavaScript | Application logic |
| HTML Canvas | Plinko board rendering |
| LocalStorage | Browser-based expense persistence |
| Google Fonts | Typography |

No frameworks. No build tools. No external JavaScript libraries.

## 🚀 Getting Started

Coin Drop is intentionally lightweight. It runs directly in your browser.

**Option 1 — Run locally**

```bash
git clone https://github.com/tambesujal406-design/coin-drop.git

cd coin-drop
```

Open `index.html` in your browser.

**Option 2 — Try it online**

Visit the live application:

**https://tambesujal406-design.github.io/coin-drop/**
## 🏗️ System Architecture

Coin Drop follows a lightweight client-side architecture built with vanilla HTML, CSS and JavaScript.

The application separates expense processing, Plinko animation, browser-based data persistence and dashboard visualization.

\<p align="center">   \<img     src="docs/coin-drop-architecture.png"     alt="Coin Drop technical architecture diagram"     width="100%"   /> \</p>

### Architecture flow

1. **User Input:** Enter an expense amount and description.
2. **Expense Parser:** Extract the amount and description.
3. **Category Detection:** Identify the likely expense category using keyword matching.
4. **Plinko Engine:** Generate a randomized coin path toward the assigned category.
5. **Canvas Rendering:** Display the board, pegs and animated coins.
6. **LocalStorage:** Persist expense records in the browser.
7. **Dashboard:** Display category jars, transaction history, budget meter and monthly spending charts.

## 🧠 Technical Highlights

A few interesting implementation details:

- **Canvas rendering:** The Plinko board and coin interactions are rendered using HTML Canvas.
- **Randomized coin paths:** Coins follow randomized half-bin-step paths across alternating peg rows.
- **Target-aware movement:** Coin paths are constrained so they finish in their assigned category bins.
- **Quick-add parsing:** A regular expression identifies amounts, including currency symbols, commas and `k` suffixes.
- **Keyword categorization:** A keyword table maps expense descriptions to categories.
- **Local persistence:** Expenses are stored using browser LocalStorage.

## 🔒 Data and Privacy

- Expense entries are stored locally in your browser using LocalStorage.
- Your entries stay on the device and browser where you created them.
- A fresh visit displays example data until you add your first expense.
- Google Fonts are loaded externally, with system-font fallbacks when offline.

## 📱 Compatibility

- Desktop browsers
- Mobile browsers
- Reduced-motion preferences are respected.

## 👨‍💻 About the Project

Coin Drop was built with AI assistance.

I directed the design, explored different approaches and went through multiple iterations until the experience felt right.

The goal was simple: **make an everyday utility feel unexpectedly fun.**

---

<p align="center">
  <strong>🪙 Your money. Your moves. Your landing places.</strong>
  <br/>
  <a href="https://tambesujal406-design.github.io/coin-drop/">Experience Coin Drop ↗</a>
  <br/><br/>
  Made with curiosity by <a href="https://github.com/tambesujal406-design">Sujal Tambe</a>
</p>

# 🏠 Home Loan Optimizer

An interactive, single-file planner for Indian home loans. It covers EMI schedules, floating rates, prepayments, **regular loan vs home-loan overdraft**, **overdraft vs FD/savings after tax**, and **construction-linked payment plans (CLP)** with staged loan payouts.

There is nothing to install, no account and no server. Open one HTML file in a browser and start planning. All calculations run locally, so your loan numbers never leave your computer.

> **Live demo:** `https://<your-username>.github.io/<repo-name>/HomeLoanOptimizer.html` *(after you enable GitHub Pages, see below)*

---

## ✨ Features

When you open the tool it asks: **planning a new loan, or checking an existing one?** You can switch at any time from the top bar (*New loan / Existing loan*).

### 🔁 My Running Loan (existing loan, quick check)
- Simple inputs: **outstanding principal, remaining tenure, current ROI, revised ROI** (plus effective month and keep-EMI / keep-tenure).
- **New EMI** and a **revised amortization schedule**, with charts of how each EMI now splits between interest and principal.
- **KPIs:**
  - EMI change per month
  - tenure change
  - interest impact of the rate change
  - interest saved by prepayments
  - closing month
- **Keep EMI vs keep tenure** compared side by side, with the cheaper option highlighted.
- **Prepayment milestones** (one-time or repeating) and **further rate changes**.
- **Prepayment suggestions**, each with a one-click **Add**:
  - the lump sum that cancels a rate hike's extra interest
  - the lump sum that keeps your original end date
  - 5% of the principal now
  - one extra EMI a year
  - 10% extra each month
  - a 5% yearly step-up

### 1 · Construction-Linked Plan
- A table for every builder demand: milestone, due date, demand, **self-paid vs via loan** (by amount or %).
- The loan paid out builds up month by month. The **loan amount used everywhere = total demands − your own contribution**.
- **Pre-EMI** (interest only) vs **Full EMI from the first payout**, compared side by side.
- **RBI loan-to-value check** (90% / 80% / 75% limits).
- Quick actions: typical 12-stage CLP template, set the self-paid share for all rows, own 20% upfront, sort by date.
- **Export / Import the CLP as JSON**. The file format is versioned and the import is forgiving, so saved plans keep working as the tool changes.

### 2 · Amortization & Scenarios
- Monthly reducing-balance schedule with an **interest vs principal breakdown** for every EMI (drag the slider).
- **Floating-rate changes** at any month, either keeping the EMI (tenure changes) or keeping the tenure (EMI changes).
- **Prepayments** at any time: one-time or repeating (monthly, quarterly, half-yearly, yearly), each set to cut tenure or cut EMI.
- **Yearly EMI step-up %**.
- Charts of the balance and of each year's payments. Schedule by calendar year, financial year or loan year, with **CSV export**.
- **Scenario snapshots** to save, compare and reload.

### 3 · Home Loan vs Overdraft
- Four cases side by side:
  - regular loan
  - regular loan with spare cash used to prepay
  - overdraft with spare cash kept in it
  - overdraft with nothing kept in it
- You set the spare cash: a starting lump sum, a monthly addition (with yearly growth), and one-off deposits or withdrawals.
- **Break-even facts:**
  - the minimum to keep in the overdraft from day one
  - a constant balance for the whole tenure, compared like for like with the regular loan paying the same EMI
  - the smallest starting lump sum given your monthly additions
  - savings per ₹1 L kept in the overdraft
  - an **idle-money** warning
- Charts of kept cash vs break-even, net debt and interest per year.

### 4 · Overdraft vs FD / Savings (Tax)
- Indian **tax slabs** (new and old regime), surcharge and 4% cess.
- Old-regime options: **80TTA / 80TTB** and **Sec 24(b)**.
- Post-tax return of each option, and the **FD rate needed to match the overdraft**.
- Net-worth comparison where every choice spends the same amount each month (overdraft, regular loan + FD, regular loan + savings).

### 5 · Insights & Suggestions
Plain-English tips worked out from your numbers: extra EMI per year, a 5% yearly step-up, the effect of a 1% rate rise, verdicts, tax notes and construction-period costs.

### ❓ User Guide (built in)
A full in-app guide: quick start, every tab explained, key concepts, FAQ, assumptions.

### General
- **Auto-compute** or a manual **Compute** button (`Ctrl + Enter`).
- Inputs **saved automatically** in the browser; **Export / Import** of all inputs as JSON.
- Light and dark mode, print-friendly, works offline, no external libraries (charts are hand-drawn SVG).
- Optional, consent-based Google Analytics on the hosted site (see *Privacy & analytics*).

---

## 🚀 Quick start

1. Download or clone this repository.
2. Double-click **`HomeLoanOptimizer.html`**. It opens in your default browser.
3. Open the **? User Guide** tab for a walkthrough.

```powershell
git clone https://github.com/<your-username>/<repo-name>.git
```

Works in current versions of Chrome, Edge, Firefox and Safari.

---

## 🌐 Hosting on GitHub Pages

1. Push this folder to a GitHub repository.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, and click **Save**.
4. After a minute the tool is live at
   `https://<your-username>.github.io/<repo-name>/HomeLoanOptimizer.html`

> 💡 To serve it at the bare repo URL (`…/<repo-name>/`), rename `HomeLoanOptimizer.html` to `index.html`.

Each visitor's inputs are stored only in *their* browser, so nothing is shared between users or sent to GitHub.

> 📊 To see visits in Google Analytics, add your Pages domain (`<your-username>.github.io`) to the GA4 web data stream (Admin → Data streams). Reports only include visitors who accept the consent banner.

---

## 📁 Project structure

```
├── HomeLoanOptimizer.html   # The whole app: HTML + CSS + JavaScript, no dependencies
└── README.md
```

---

## 💾 Data files

| File | Created by | Contains |
|---|---|---|
| `home_loan_scenario.json` | **Export** (top bar) | Every input: loan, rates, scenarios, overdraft, tax, CLP, snapshots |
| `CLP_YYYY-MM-DD.json` | **Export CLP (JSON)** (tab 1) | Only the construction-linked payment plan |
| `amortization_schedule.csv`, `revised_amortization_schedule.csv`, `hl_vs_od_yearly.csv`, `od_vs_fd_savings.csv` | CSV buttons | Tables for Excel / Sheets |

### CLP file format (schema v1)

```json
{
  "format": "home-loan-optimizer/clp",
  "schemaVersion": 1,
  "exportedAt": "2026-12-12T10:00:00.000Z",
  "currency": "INR",
  "propertyCost": 6250000,
  "emiStart": "2029-11",
  "repaymentMode": "preemi",
  "useInAnalyses": true,
  "totals": { "demand": 6250000, "selfPaid": 1250000, "loan": 5000000 },
  "milestones": [
    { "seq": 1, "name": "Booking amount", "dueDate": "2027-01-01",
      "demand": 625000, "selfPaid": 625000, "loan": 0, "percentOfCost": 10 }
  ]
}
```

Import is forgiving. It also accepts:
- the full-tool export file, or a plain array of milestones;
- other key names (`milestone`/`title`, `date`/`due`, `amount`, `self`/`own`, `loanAmount`, …);
- amounts as text (`"₹6,25,000"`), and dates as `YYYY-MM-DD`, `YYYY-MM`, `DD/MM/YYYY` or `DD-MM-YYYY`;
- `selfPaid` worked out as `demand − loan` when missing.

Unknown fields are ignored, and rows it can't read are listed after import.

---

## 🧮 How the numbers are calculated

- **EMI:** `P · r · (1+r)^n / ((1+r)^n − 1)` with `r` = yearly rate / 12, worked out month by month on the reducing balance.
- **Rate changes:** with *keep EMI*, the tenure adjusts. If the EMI no longer covers the month's interest, it is raised and a warning is shown. With *keep tenure*, the EMI is recalculated over the remaining months.
- **Prepayments** reduce principal in their month. *Cut EMI* recalculates the EMI over the original end date.
- **Overdraft:** interest = `max(0, outstanding − kept cash) × rate / 12`. The EMI is based on the overdraft rate.
- **Construction plan:** each part is added to the loan in its due month. In pre-EMI mode only interest is paid until the EMI start month, and the tenure counts from there. In full-EMI mode the EMI is recalculated at each payout towards a fixed end date.
- **FD / savings:** interest compounds quarterly and tax is taken each March (end of the financial year). Every choice in the tax comparison has the same total monthly outflow.

### Assumptions & limitations
- Monthly accuracy: banks that use daily balances, broken-period interest, rounding or fees will differ slightly.
- Tax: new-regime slabs from FY 2025-26 onwards and old-regime slabs, with 4% cess. The Sec 87A rebate and TDS timing are ignored. Sec 24(b) is modelled for a self-occupied home, up to ₹2 L.
- RBI LTV limits are applied to the CLP total.

---

## 🔒 Privacy & analytics

- **Loan data stays local.** Inputs are kept in your browser (`localStorage`) and in files you choose to export. They are never sent anywhere. Clearing browsing data or using a private window removes saved inputs, so keep an exported backup.
- **Google Analytics 4 (opt-in, hosted site only).** On the hosted website, a banner asks visitors for consent. `gtag.js` is **not loaded at all** until they click *Accept*, and Google Signals and ad personalisation are turned off. When a visitor declines or withdraws consent (footer → *Analytics preferences*), tracking stops and `_ga` cookies are removed.
- **Opened as a local file** (`file://`), the tool never loads analytics and makes no network requests.
- Events record only feature usage, never amounts, rates or personal data:

| Event | Parameters |
|---|---|
| `select_mode` | `mode` (new / existing), `source` (welcome / top_bar) |
| `tab_view` | `tab`, `mode` |
| `compute_click` | `mode`, `tab` |
| `preset_click` | `area`, `preset` |
| `add_suggestion` | `freq` |
| `add_row` | `list` |
| `snapshot_save`, `snapshot_load`, `clp_template`, `print` | — |
| `file_export` | `file_type`, `format` |
| `file_import` | `file_type` (full_scenario / clp) |

**Using your own GA property:** change the `GA_ID` constant near the top of the script in `HomeLoanOptimizer.html` (search for `GA_ID`). Set it to `'G-XXXXXXXXXX'` to turn analytics off entirely.

---

## 🤝 Contributing

Issues and pull requests are welcome. The app is plain HTML/CSS/JS in one file:
- `simulate()`: the monthly loan engine (regular loan and overdraft)
- `computeAll()`: runs every scenario and the break-even calculations
- `computeTax()`, `computeCons()`, `buildInsights()`: the tax, construction and insight modules
- `lineChart()` / `barChart()`: the SVG chart helpers

Please keep it dependency-free so it keeps working offline from a single file.

---

## ⚠️ Disclaimer

For planning and learning only. **Not financial, tax or legal advice.** Check final numbers with your lender and a qualified tax adviser before deciding.

## 📄 License

Add a license of your choice (for example MIT) as `LICENSE` before publishing.

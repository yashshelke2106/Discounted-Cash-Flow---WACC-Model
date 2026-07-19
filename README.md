# Financial Modeling & Valuation Portfolio — DCF / WACC

A hands-on collection of financial models built in Excel, progressing from time-value-of-money fundamentals to a full three-statement discounted cash flow (DCF) valuation with a WACC build-up. Each folder is a self-contained model that layers onto the previous one, ending in a complete enterprise-to-equity valuation.

---

## What this demonstrates

- **Three-statement modeling** — integrated P&L, Balance Sheet, and Cash Flow Statement driven off input assumptions
- **Discounted Cash Flow (DCF)** — forecasting unlevered free cash flow, discounting to present value, and terminal value estimation
- **WACC build-up** — cost of equity via CAPM, after-tax cost of debt, and capital-structure weighting
- **Enterprise → Equity bridge** — moving from enterprise value to equity value via net debt and cash
- **Time value of money** — PV/FV, IRR, and loan amortization foundations
- **Assumption-driven design** — clean separation of inputs, calculations, and outputs

---

## Repository structure

The folders are numbered to follow the modeling learning path — start at `01` and work up.

| # | Folder | Model | Key concepts |
|---|--------|-------|--------------|
| 01 | `01-time-value-of-money/` | Time Value of Money | PV & FV, IRR, loan amortization, date functions |
| 02 | `02-financial-statements/` | Financial Statement Analysis | Multi-year P&L construction from source data (FY2018–FY2020) |
| 03 | `03-dcf-practice-model/` | DCF Practice Model | Input assumptions → 3-statement build → DCF valuation |
| 04 | `04-full-valuation-dcf-wacc/` | Full Valuation (DCF + WACC) | End-to-end model: revenue build, schedules, WACC, DCF |

---

## Model highlights

### 04 — Full Valuation (capstone)

The complete model flows from raw inputs to an equity valuation:

**Inputs** → P&L Input, Balance Sheet Input, Revenue Modelling, Other Items, Schedules
**Statements** → P&L, Balance Sheet, Cash Flow Statement
**Valuation** → WACC, DCF

**WACC build-up**

- Cost of equity via CAPM: `Risk-free Rate + Beta × Market Risk Premium`
- After-tax cost of debt
- Weighted by market-based equity and debt capital structure

**DCF valuation**

- Projects unlevered free cash flow across the explicit forecast horizon
- Discounts each year at the WACC-derived discount factor
- Adds a discounted terminal value to the sum of PV of forecast cash flows for **enterprise value**
- Bridges to **equity value** by adjusting for debt and cash

### 03 — DCF Practice Model

A cleaner, indexed version of the same discipline: assumption sheets (P&L and Balance Sheet) drive the three statements, which feed a standalone DCF valuation tab. Includes an index sheet mapping inputs to outputs.

### 02 — Financial Statement Analysis

Builds P&L statements across three fiscal years (FY2018–FY2020) from a structured database, reinforcing how source data rolls up into reported financials.

### 01 — Time Value of Money

Foundational quantitative finance: present and future value, internal rate of return (IRR), and loan amortization schedules.

---

## How to use

1. Open any folder and launch the `.xlsx` file in Microsoft Excel (or a compatible spreadsheet app).
2. Blue/input cells are assumptions — change them to see the model recalculate.
3. Follow the folder order (`01` → `04`) to see each concept build on the last.

> **Note:** These models are educational coursework (FMV — Financial Modeling & Valuation). Figures are illustrative and not investment advice.

---

## Tech

- Microsoft Excel (`.xlsx`) — formulas, financial functions, and linked worksheets
- No macros or external dependencies required

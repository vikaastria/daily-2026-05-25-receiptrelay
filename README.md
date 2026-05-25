# ReceiptRelay

## What this is
ReceiptRelay is a one-page vanilla MVP that turns messy expense notes into a clean reimbursement summary.

## Problem
Expense claims often arrive as OCR dumps, chat snippets, or incomplete notes, which makes finance review slow and error-prone.

## Solution
ReceiptRelay extracts the likely vendor, amount, date, category, and missing fields, then generates a finance-ready memo and a short next-step checklist.

## Theme
Paper receipt / vintage ledger palette.

## Run locally
```bash
open index.html
```

Or serve it locally:
```bash
python3 -m http.server 8000
```

## Deployment notes
The project is published to https://daily.verivibe.dev.

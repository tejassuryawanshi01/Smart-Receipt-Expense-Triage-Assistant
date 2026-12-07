# Smart Receipt & Expense Triage Assistant

A Jupyter Notebook mini-project that builds an end-to-end expense triage pipeline using the Google GenAI Python SDK (`gemini-3.5-flash-lite`). It accepts raw text descriptions and/or receipt images, extracts structured expense records, converts foreign currencies to INR via function calling, applies automated triage rules, logs entries to local CSV and JSON ledgers, streams a summary back to the user, and reports per-request token usage and API costs.

## Features

- **Multimodal & Text Input**: Process either plain-text expense notes, receipt images (loaded with Pillow), or both together via `process_expense()`.
- **Structured Output Extraction**: Enforces a Pydantic schema (`ExpenseItem`) with JSON output for `expense_date`, `merchant`, `amount`, `currency`, `category`, and `items_summary`.
- **Automated Currency Conversion**: Uses Gemini function calling (`convert_currency`) to convert `INR`, `USD`, `EUR`, `GBP`, and `AED` amounts into `INR`.
- **Rule-Based Expense Triage & Ledger Persistence**: Logs verified entries via `log_expense_to_ledger` into both `expenses_ledger.csv` and `expenses_ledger.json` with automated triage statuses:
  - `HIGH_PRIORITY_REVIEW`: `amount_inr >= 5000`
  - `MEDIUM_REVIEW`: `category == "Travel & Transport"` and `amount_inr >= 1500`
  - `AUTO_APPROVED`: all other expenses
- **Streaming Summary**: Streams a formatted summary of the logged expense using `generate_content_stream`.
- **Token & Cost Reporting**: `CostTracker` aggregates input/output tokens across all pipeline steps and reports estimated cost in USD and INR.

## Project Structure

```text
.
├── Smart Receipt & Expense Triage Assistant.ipynb   # Main notebook with full pipeline & example
├── README.md                                        # Project documentation
└── .gitignore                                       # Git ignore rules
```

Running the notebook generates:
- `expenses_ledger.csv` — CSV ledger of triaged expenses
- `expenses_ledger.json` — JSON ledger of triaged expenses

## Prerequisites

- Python 3.12+ (tested with a `conda_venv` Python 3.12.15 Jupyter kernel)
- A Google Gemini API key

## Installation

1. Create and activate a virtual environment (optional, recommended):
   ```bash
   python -m venv .venv
   # Windows PowerShell
   .\.venv\Scripts\Activate.ps1
   # macOS / Linux
   source .venv/bin/activate
   ```

2. Install the required packages:
   ```bash
   pip install google-genai pillow pydantic jupyter
   ```

## Usage

1. Open `Smart Receipt & Expense Triage Assistant.ipynb` in Jupyter Lab, Jupyter Notebook, or VS Code.
2. In the first code cell, replace `"Your API Key"` in `API_KEY` with your Gemini API key (or set `API_KEY = ""` to be prompted at runtime).
3. Run the cells sequentially:
   - **Cell 1**: Sets up `ExpenseItem`, `convert_currency()`, `log_expense_to_ledger()`, and `CostTracker`.
   - **Cell 2**: Defines `process_expense()` and runs a sample text expense (`"Paid 24 USD for cloud hosting services on Vercel today."`).
4. To test with a receipt image, uncomment Example 2 in the second code cell and supply a valid `image_path`:
   ```python
   process_expense(
       client,
       image_path="receipt.jpg",
       text_input="Log this receipt.",
   )
   ```

## Expense Categories

The `ExpenseItem` schema classifies expenses into one of the following categories:
- `Food & Dining`
- `Travel & Transport`
- `Groceries`
- `Utilities & Bills`
- `Shopping`
- `Other`

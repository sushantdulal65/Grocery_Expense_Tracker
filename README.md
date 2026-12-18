# Grocery Expense Tracker

A console-based **C++** application for tracking and managing shared grocery expenses by receipt number, with persistent file storage so records are saved across program runs.

## Features
- **CRUD Operations:** Add, display, edit, and delete grocery transaction records by receipt number.
- **Display Options:** View either a single transaction by receipt number or the entire expense record.
- **Shared Expense Tracking:** Tracks who paid and the list of people sharing each item (`shared_with`).
- **Persistent Storage:** Uses C++ file handling (`Grocery_Record.txt`) to load records on startup and save updates on exit.

## Tech Stack
- **Language:** C++

## Files
- `Grocery.h` — Class declaration and data structures
- `Grocery.cpp` — Implementation of grocery expense tracking logic
- `main.cpp` — Program entry point and menu interface
- `Grocery_Record.txt` — Persistent storage file for transaction records

## How to Run Locally

1. Clone the repository:
   ```bash
   git clone [https://github.com/sushantdulal65/Grocery_Expense_Tracker.git](https://github.com/sushantdulal65/Grocery_Expense_Tracker.git)
   cd Grocery_Expense_Tracker
   ```

2. Compile the program:
   ```bash
   g++ main.cpp Grocery.cpp -o tracker
   ```

3. Run the executable:
   ```bash
   ./tracker
   ```
   *(On Windows Command Prompt, run `tracker.exe`.)*

## Planned Improvements
- Resolve duplicate `shared_with` entries when displaying records across multiple calls
- Separate internal row numbering (`S.N.`) from user-facing receipt numbers
- Add Splitwise-style balance calculations (`owes` / `is owed`)

# Customer Call List — Data Cleaning with Pandas

A data cleaning project demonstrating core Pandas techniques used to take a messy, inconsistent customer dataset and turn it into a clean, usable list ready for outreach.

## 📋 Project Overview

The raw dataset (`customer call list.xlsx`) simulates a real-world messy customer database, containing common data quality issues such as:
- Duplicate records
- Inconsistent text formatting (extra characters, symbols, underscores)
- Unformatted and inconsistent phone numbers
- Combined address fields (street, state, zip in a single column)
- Inconsistent Yes/No/Y/N values
- Missing values (NaN, "N/a", empty strings)
- Irrelevant/unnecessary columns

## 🛠 Skills & Techniques Demonstrated

| Technique | Purpose |
|---|---|
| `drop_duplicates()` | Removing duplicate customer entries |
| `drop(columns=...)` | Removing irrelevant columns (e.g., `Not_Useful_Column`) |
| `str.lstrip()` / `str.rstrip()` / `str.strip()` | Cleaning stray characters from names (e.g., `...Potter`, `/White`, `Flenderson_`) |
| `str.replace()` with regex | Removing non-alphanumeric characters from phone numbers |
| Custom `.apply()` with lambda | Formatting phone numbers into a consistent `123-456-7890` pattern |
| `str.split(..., expand=True)` | Splitting a combined address column into `street_address`, `state`, and `zip_code` |
| `str.replace()` on categorical text | Standardizing inconsistent values (e.g., `Yes`/`No` → `Y`/`N`) |
| `fillna()` / `replace()` | Handling missing values and placeholder text like `"N/a"` |
| Conditional row removal (`for` loop with `.drop()`) | Removing rows where `Do_Not_Contact == "Y"` |
| `dropna(subset=...)` | Removing rows with missing phone numbers |
| `reset_index(drop=True)` | Resetting the DataFrame index after row removals |

## 📁 Files

- `customer call list.xlsx` — the raw, messy source dataset
- Jupyter Notebook — step-by-step cleaning process with explanations at each stage

## 🔄 Cleaning Workflow

1. **Load the data** with `pandas.read_excel()`
2. **Remove duplicates** and drop unnecessary columns
3. **Clean text fields** (Last Name) by stripping stray punctuation
4. **Standardize phone numbers** — strip special characters, then reformat to a consistent pattern
5. **Split the Address column** into separate street, state, and zip code fields
6. **Standardize categorical columns** (Do_Not_Contact) to consistent Y/N values
7. **Handle missing data** using `fillna()` and `dropna()`
8. **Filter out unusable records** — remove customers marked "Do Not Contact" and those with missing phone numbers
9. **Reset the index** for a clean, final dataset ready for use

## 💡 Key Takeaways

This project highlights a realistic, end-to-end data cleaning workflow — the kind of preprocessing step that comes before any meaningful analysis or reporting. It demonstrates practical handling of:
- Text/string cleaning
- Regex-based pattern matching
- Data type consistency
- Missing data strategies
- Row/column filtering based on business logic

## 📬 Contact

- Email: ziar7152@gmail.com
- GitHub: [github.com/zia250](https://github.com/zia250)

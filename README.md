# Airbnb NYC Listings & Bookings Analytics — End-to-End Power BI Case Study

An end-to-end Business Intelligence and Power BI analytics case study modeled on Airbnb NYC listing and booking transactions. This project transforms raw, intentionally dirty multi-table data into a clean star-schema data model, 23 custom DAX measures, and an executive-ready interactive Power BI dashboard.

## Live Interactive Report & Preview

- **Live Power BI Dashboard:** [View Interactive Report](https://app.powerbi.com/view?r=eyJrIjoiZjkzZjZhNDctZDRmOS00ZGEwLWE2YjEtODNlYzY1MWNjOTEzIiwidCI6ImMzOTczYTQ5LWE2ZjQtNDBkMC04YjUwLTRjNDBmZjRlYWJjMiJ9)
- **Executive Overview Preview:**
  ![Airbnb Executive Overview Dashboard](Airbnb_Executive_Overview.png)

## Executive Dashboard Highlights

- **Headline KPIs:** `$176.08M` Total Revenue (`+47.4%` YoY), `$235.56` Avg Nightly Rate, `48.8%` Occupancy Rate, `3.92` Avg Review Score, and `20.0%` Cancellation Rate.
- **Interactive Slicers:** Filter dynamically by Room Type (`Entire home/apt`, `Hotel room`, `Private room`, `Shared room`) and Year (`2023`–`2026`).
- **Core Visuals:**
  - *Total Revenue by Month & Year* multi-year trend comparison
  - *Total Bookings by Neighbourhood* (top NYC neighbourhoods led by Bronx, Crown Heights, Harlem, Chelsea, and East Village)
  - *Total Bookings by Room Type* share breakdown (`56.16%` Entire home/apt, `31.22%` Private room)
  - *Occupancy Rate by Month* and *RevPAR vs. Avg Nightly Rate by Month* yield tracking

## Star Schema Data Model

The data model follows a single-direction, one-to-many (`Dim → Fact`) star schema architecture:

```text
                  ┌─────────────────┐
                  │    dim_date     │
                  │  (1,127 rows)   │
                  └────────┬────────┘
                           │ date_key (1:*)
                           ▼
┌─────────────────┐   ┌─────────────────┐   ┌─────────────────┐
│    dim_host     │──►│  fact_bookings  │◄──│  dim_property   │
│    (50 rows)    │   │ (100,000 clean) │   │    (80 rows)    │
└─────────────────┘   └────────┬────────┘   └─────────────────┘
     host_id (1:*)             ▲                 listing_id (1:*)
                               │ location_id (1:*)
                      ┌────────┴────────┐
                      │  dim_location   │
                      │    (20 rows)    │
                      └─────────────────┘
```

| Table | Role | Description & Grain |
| :--- | :--- | :--- |
| **`fact_bookings.csv`** | Fact Table | Central transaction table (`100,200` raw rows → `100,000` deduplicated rows; 1 row per booking) |
| **`dim_property.csv`** | Dimension | 80 NYC property listings (`room_type`, `property_type`, `accommodates`, `bedrooms`, `bathrooms`, `amenities_count`, `base_price`) |
| **`dim_host.csv`** | Dimension | 50 Airbnb host profiles (`host_name`, `host_since`, `host_response_rate`, `superhost_flag`, `host_listings_count`) |
| **`dim_location.csv`** | Dimension | 20 NYC neighbourhoods across all 5 boroughs with latitude, longitude, and ZIP code |
| **`dim_date.csv`** | Dimension | 1,127 calendar dates (`Jan 2023` – `Jan 2026`) with year, quarter, month, week, weekend, and US holiday flags |

## Data Cleaning & ETL (Power Query)

10 intentional data quality issues across all 5 CSV files were identified and remediated in Power Query before loading into the model:

| Table | Column | Issue Identified | Power Query Fix Applied |
| :--- | :--- | :--- | :--- |
| `fact_bookings` | `booking_id` | 200 duplicate booking records | Deduplicated via `Table.Distinct(Source, {"booking_id"})` |
| `fact_bookings` | `price` | ~3,000 rows formatted as text with `$` and commas | Stripped `$` and `,` via `Text.Remove` and converted to Decimal Number |
| `fact_bookings` | `review_score` | ~1,500 rows exceeding valid `5.0` scale | Filtered valid records (`[review_score] <= 5.0`) |
| `fact_bookings` | `minimum_nights` | ~800 rows with `<= 0` nights | Filtered valid stays (`[minimum_nights] >= 1`) |
| `fact_bookings` | `availability_365` | ~600 rows containing sentinel error `999` | Replaced `999` with `null` |
| `dim_host` | `host_name` | 3 null/empty host names | Replaced `null` with `"Unknown Host"` |
| `dim_host` | `host_response_rate` | 3 rows stored as decimals (`0.85`) instead of `%` | Normalized values `< 1` (`* 100`) and formatted as Percentage |
| `dim_property` | `bedrooms` | 5 null values on studio units | Replaced `null` with `0` to represent studio listings |
| `dim_location` | `latitude` | 2 rows with leading/trailing whitespace | Trimmed whitespace via `Text.Trim` and cast to Decimal Number |
| `dim_date` | `month_name` | 730 rows with inconsistent capitalization | Standardized casing using `Text.Proper` |

## DAX Measures Architecture

All **23 DAX measures** are organized inside a dedicated `_Measures` calculation table across six display folders:

- **Core Revenue KPIs:** `Total Revenue`, `Total Bookings`, `Avg Nightly Rate`, `RevPAR`, `Avg Revenue Per Booking`
- **Occupancy:** `Occupancy Rate`, `Cancellation Rate`, `Avg Nights Per Booking`
- **Time Intelligence:** `Revenue PM`, `MoM Revenue Growth %`, `Revenue PY`, `YoY Revenue Growth %`, `Revenue YTD`
- **Review & Quality:** `Avg Review Score`, `Total Reviews`, `High Rating %`
- **Host Performance:** `Superhost Revenue`, `Superhost Revenue %`, `Superhost Avg Review`, `Total Active Hosts`
- **KPI Formatting:** `MoM Arrow Label`, `YoY Arrow Label`, `Revenue Label`

## Repository Contents

```text
├── Power BI End to End Project/
│   └── End to End Project.pbix         # Completed Power BI Desktop report
├── fact_bookings.csv                   # Raw booking transactions fact dataset
├── dim_property.csv                    # Property listings dimension dataset
├── dim_host.csv                        # Host profiles dimension dataset
├── dim_location.csv                    # NYC neighbourhoods & coordinates dimension dataset
├── dim_date.csv                        # Calendar & holiday dimension dataset
├── Airbnb_Data_Dictionary.pdf          # Complete schema, ETL rules, relationship map & 23 DAX definitions
├── Airbnb_BRD.pdf                      # Business Requirements Document defining project scope & goals
├── Airbnb_BI_Branding_Guidelines.pptx  # Visual identity, typography & color palette standards
├── Airbnb_PowerBI_Theme.json           # Custom Power BI JSON theme (#FF5A5F coral, #00A699 teal, #FC642D orange)
├── airbnb Canvas backgound.svg         # Custom branded report canvas background
└── Airbnb_Executive_Overview.png       # High-resolution screenshot of the Executive Overview page
```

## How to Reproduce Locally

1. Clone this repository to your local machine.
2. Open `Power BI End to End Project/End to End Project.pbix` in **Power BI Desktop** (or import the 5 CSV files into a blank `.pbix` file).
3. If building from raw CSVs, apply the Power Query cleaning rules documented in `Airbnb_Data_Dictionary.pdf`, establish the 1:* relationships (`dim_*` → `fact_bookings`), and import `Airbnb_PowerBI_Theme.json` via **View → Themes → Browse for themes**.
4. Review `Airbnb_BRD.pdf` and `Airbnb_BI_Branding_Guidelines.pptx` for business context and layout specifications.
````[cite: 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16]


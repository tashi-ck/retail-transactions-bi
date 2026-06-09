# 🏪 Retail Transactions — End-to-End Business Intelligence Project

A full-stack **data engineering and business intelligence project** built entirely on the Microsoft BI stack. Covers the complete pipeline from raw heterogeneous source data through ETL, a star schema data warehouse, an SSAS OLAP cube, and four published Power BI reports.

The project uses a retail e-commerce dataset and walks through every layer of a production BI architecture — ingestion, staging, dimensional modelling, cube design, and interactive reporting.

---

## 🛠️ Tech Stack

![SQL Server](https://img.shields.io/badge/SQL%20Server-CC2927?style=flat&logo=microsoftsqlserver&logoColor=white)
![SSIS](https://img.shields.io/badge/SSIS-0078D4?style=flat&logo=microsoft&logoColor=white)
![SSAS](https://img.shields.io/badge/SSAS-0078D4?style=flat&logo=microsoft&logoColor=white)
![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=flat&logo=powerbi&logoColor=black)
![T-SQL](https://img.shields.io/badge/T--SQL-CC2927?style=flat&logo=microsoftsqlserver&logoColor=white)
![Excel](https://img.shields.io/badge/Excel-217346?style=flat&logo=microsoftexcel&logoColor=white)

| Layer | Technology |
|-------|-----------|
| Database Engine | SQL Server 17.0 |
| ETL Pipeline | SSIS (SQL Server Integration Services) |
| OLAP Cube | SSAS (SQL Server Analysis Services — Multidimensional) |
| Reporting | Power BI Desktop + Power BI Service |
| OLAP Client | Microsoft Excel (PivotTable via SSAS live connection) |
| Query Language | T-SQL, MDX |
| IDE | Visual Studio 2022 + SSDT |

---

## 🏗️ Full Architecture

```
┌──────────────────────────────────────────────────────────────────────┐
│                          SOURCE LAYER                                │
│                                                                      │
│  Customer_Data.csv   Customer_Address.csv   Product_Data.xlsx        │
│  feedback.txt   SQL: Orders  Order_Items  Shipping                   │
└───────────────────────────────┬──────────────────────────────────────┘
                                │  SSIS Extract
                                ▼
┌──────────────────────────────────────────────────────────────────────┐
│                         STAGING LAYER                                │
│                    Retail_Transactions_Staging                       │
│                                                                      │
│  StgCustomer  StgCustomerAddresses  StgProduct  StgFeedback          │
│  StgOrder  StgOrderItem  StgShipping                                 │
│                                                                      │
│  → Data Profiling  → Cleansing  → Null Handling  → Type Conversion   │
└───────────────────────────────┬──────────────────────────────────────┘
                                │  SSIS Transform + Load
                                ▼
┌──────────────────────────────────────────────────────────────────────┐
│                      DATA WAREHOUSE LAYER                            │
│                     Retail_Transactions_DW                           │
│                                                                      │
│  FactSales (accumulating)   DimCustomer (SCD Type 2)   DimDate       │
│  DimProduct   DimShipping   DimFeedback                              │
│  DimOrderStatus   DimPaymentMethod                                   │
└───────────────────────────────┬──────────────────────────────────────┘
                                │  SSAS Data Source
                                ▼
┌──────────────────────────────────────────────────────────────────────┐
│                          CUBE LAYER                                  │
│                    Retail_Transactions_SSAS                          │
│                    Cube_Retail_Transactions                          │
│                                                                      │
│  7 Measures   7 Dimensions   3 Hierarchies                           │
│  Calendar │ Product Classification │ Customer Location               │
└──────────────────┬───────────────────────────┬───────────────────────┘
                   │                           │
                   ▼                           ▼
        ┌─────────────────┐         ┌──────────────────────┐
        │  Excel          │         │  Power BI Desktop     │
        │  PivotTables    │         │  Connect Live         │
        │  OLAP Operations│         │  4 Published Reports  │
        └─────────────────┘         └──────────────────────┘
```

---

## 📁 Repository Structure

```
retail-transactions-bi/
│
├── 📂 01_data_warehouse/
│   │
│   ├── 📂 database/
│   │   └── Retail_Transactions_DW.bak        # Full SQL Server backup
│   │
│   └── 📂 ssis/
│       ├── DWBI_Assignment_1.sln
│       ├── 1_Extract_To_Staging.dtsx
│       ├── 2_Load_Dimensions.dtsx
│       ├── 3_Load_FactSales.dtsx
│       └── 4_Update_Accumulating_Fact.dtsx
│
├── 📂 02_ssas_cube/
│   └── Retail_Transactions_SSAS/
│       ├── Retail_Transactions_SSAS.sln
│       ├── Retail_Transactions_SSAS.dwproj
│       ├── DS_Retail_Transactions_DW.ds
│       ├── DSV_Retail_Transactions_DW.dsv
│       ├── Cube_Retail_Transactions.cube
│       ├── Dim Date.dim
│       ├── Dim Customer.dim
│       ├── Dim Product.dim
│       ├── Dim Payment Method.dim
│       ├── Dim Shipping.dim
│       ├── Dim Order Status.dim
│       └── Dim Feedback.dim
│
├── 📂 03_powerbi/
│   └── RetailTransactions_PowerBI_Reports.pbix
│
├── 📂 04_excel/
│   └── Retail_Transactions_workbook.xlsx
│
├── 📂 data/
│   ├── Customer_Data.csv
│   ├── Customer_Address.csv
│   ├── Product_Data.xlsx
│   └── feedback.txt
│
├── .gitignore
├── .gitattributes
└── README.md
```

---

## Part 1 — Data Warehouse

### Star Schema

```
                       ┌─────────────┐
                       │   DimDate   │
                       └──────┬──────┘
                              │
  ┌──────────────┐     ┌──────┴──────────┐     ┌──────────────────┐
  │ DimCustomer  │     │   FactSales     │     │   DimProduct     │
  │ (SCD Type 2) ├────▶│   SalesSK  PK  │◀────┤  ProductCategory │
  └──────────────┘     │   CustomerSK   │     │  ProductBrand    │
                       │   ProductSK    │     └──────────────────┘
  ┌──────────────┐     │   OrderDateKey │     ┌──────────────────┐
  │ DimShipping  ├────▶│   ShippingSK   │◀────┤ DimPaymentMethod │
  └──────────────┘     │   PaymentMthSK │     └──────────────────┘
                       │   OrderStatSK  │
  ┌──────────────┐     │   FeedbackSK   │     ┌──────────────────┐
  │DimOrderStatus├────▶│   Quantity     │◀────┤   DimFeedback    │
  └──────────────┘     │   Net_Amount   │     └──────────────────┘
                       │   Total_Amount │
                       │   Discount_Amt │
                       └────────────────┘
```

### ETL Pipeline — SSIS

Four packages execute sequentially to maintain referential integrity.

```
Package 1 — Extract to Staging
  Flat File Source  → StgCustomer, StgCustomerAddresses
  Excel Source      → StgProduct
  Flat File Source  → StgFeedback
  OLE DB Source     → StgOrder, StgOrderItem, StgShipping
  * Truncate event handlers fire before each load — idempotent reruns

Package 2 — Load Dimensions
  DimProduct        → Stored Procedure (upsert on AlternateProductID)
  DimCustomer       → SSIS SCD Component (Type 2 — full history tracking)
  DimShipping       → Stored Procedure (composite key deduplication)
  DimFeedback       → Stored Procedure (upsert on AlternateFeedbackID)
  DimDate           → Pre-populated date spine
  DimOrderStatus    → Static insert (4 status values)
  DimPaymentMethod  → Static insert (4 payment types)

Package 3 — Load FactSales
  Merge Join        (Orders + OrderItems on Transaction_ID)
  Lookup ×7         (Resolve all 7 surrogate keys)
  Derived Column    (InsertDate, ModifiedDate, accm_txn_create_time)
  OLE DB Dest       → FactSales

Package 4 — Update Accumulating Fact
  OLE DB Source     (Transaction_Completion table)
  Lookup            (Retrieve accm_txn_create_time)
  Derived Column    (Calculate txn_process_time_hours)
  OLE DB Command    (UPDATE FactSales — complete_time + process_hours)
```

### Slowly Changing Dimension — Type 2

`DimCustomer` preserves full history of customer attribute changes. Customer address was separated into its own source file specifically to enable address-level change tracking independently of demographic changes.

```sql
-- On change detected:
-- 1. Expire the current active record
UPDATE DimCustomer
SET EndDate = GETDATE()
WHERE AlternateCustomerID = @ID AND EndDate IS NULL;

-- 2. Insert new record with updated values
INSERT INTO DimCustomer (..., StartDate, EndDate)
VALUES (..., GETDATE(), NULL);
```

### Accumulating Fact Table

`FactSales` tracks the full transaction lifecycle with three milestone columns:

```sql
ALTER TABLE dbo.FactSales ADD
    accm_txn_create_time   DATETIME,   -- Set on initial ETL load
    accm_txn_complete_time DATETIME,   -- Updated when transaction completes
    txn_process_time_hours FLOAT;      -- Calculated duration in hours
```

---

## Part 2 — SSAS Cube

### Measures

| Measure | Description |
|---------|-------------|
| Net Amount | Revenue after discounts |
| Total Amount | Gross transaction value |
| Discount Amount | Total discounts applied |
| Quantity | Units sold |
| Unit Price | Per-unit price |
| Txn Process Time Hours | Duration from creation to completion |
| Fact Sales Count | Transaction count |

### Hierarchies

Three user-defined hierarchies enabling multi-level navigation:

```
📅 Calendar (DimDate)
   Year → Quarter Name → Month Name → Date

🏷️ Product Classification (DimProduct)
   Product Category → Product Brand → Product Type → Product Name

🌍 Customer Location (DimCustomer)
   Country → State → City → Zipcode
```

---

## Part 3 — Excel OLAP Operations

Connected via Data Connection Wizard → Analysis Services → Windows Authentication.

| Operation | What it does | How demonstrated |
|-----------|-------------|-----------------|
| **Roll-up** | Month → Year aggregation | Replaced MonthName with Year in PivotTable rows |
| **Drill-Down** | Year → Quarter → Month → Date | Used + expand icons on Calendar hierarchy levels |
| **Slice** | Single dimension filter | Payment_Method slicer → Credit Card only |
| **Dice** | Multi-dimension filter | Payment_Method = Credit Card AND Order_Status = Delivered |
| **Pivot** | Swap row and column axes | ProductCategory ↔ Year axis rotation |

---

## Part 4 — Power BI Reports

Connected to SSAS in **Connect Live** mode — queries execute in SSAS, no data import into Power BI.

### Report 1 — Sales Performance Matrix
Cross-tab Matrix visual with nested row groupings and year columns.
- Rows: `Product Category → Product Brand`
- Columns: `Year`
- Values: `Net Amount`, `Quantity`
- Row/column subtotals enabled

### Report 2 — Sales Insights & Cascading Filters
Two slicers wired with Edit Interactions so selecting a Category filters the Brand slicer automatically. Three supporting visuals — bar chart, line chart, donut — all respond to both slicers.

### Report 3 — Hierarchical Drill-Down
Column chart using the Calendar hierarchy on X-axis. Clicking any bar drills into the next level — Year → Quarter → Month → Date. KPI cards update dynamically at each level showing the total for the current drill context.

### Report 4 — Summary → Detail Drill-Through
Two-page report. Right-clicking a category bar on Page 1 navigates to Page 2, which auto-filters all its visuals to that category. Back button returns to the summary.

---

## 🚀 Getting Started

### Prerequisites
- SQL Server 2017+ with Analysis Services (Multidimensional mode)
- SSMS (SQL Server Management Studio)
- Visual Studio 2022 with SSDT extension
- Power BI Desktop (latest)
- Microsoft Excel 2016+
- Git LFS installed (`git lfs install`)

### Step 1 — Restore the Data Warehouse
```sql
RESTORE DATABASE [Retail_Transactions_DW]
FROM DISK = 'C:\path\to\Retail_Transactions_DW.bak'
WITH MOVE 'Retail_Transactions_DW'
     TO 'C:\SQL\Retail_Transactions_DW.mdf',
     MOVE 'Retail_Transactions_DW_log'
     TO 'C:\SQL\Retail_Transactions_DW_log.ldf',
     REPLACE;
```

### Step 2 — Run the SSIS ETL
```
1. Open 01_data_warehouse/ssis/DWBI_Assignment_1.sln in Visual Studio
2. Update connection strings to your SQL Server instance name
3. Run packages in order:
   1_Extract_To_Staging → 2_Load_Dimensions → 3_Load_FactSales → 4_Update_Accumulating_Fact
```

### Step 3 — Deploy the SSAS Cube
```
1. Open 02_ssas_cube/Retail_Transactions_SSAS/Retail_Transactions_SSAS.sln
2. Right-click project → Properties → update Deployment Server
3. Build → Deploy
4. Verify in SSMS: connect to Analysis Services → Databases
```

### Step 4 — Open Power BI
```
1. Open 03_powerbi/RetailTransactions_PowerBI_Reports.pbix
2. Sign in with Windows Authentication when prompted
3. Home → Refresh
```

### Step 5 — Open Excel
```
1. Open 04_excel/Retail_Transactions_workbook.xlsx
2. Enable connections → Data tab → Refresh All
```

### Refreshing after data changes
```
1. SSMS → Connect to Analysis Services
   → Right-click Retail_Transactions_SSAS → Process → Process Full

2. Excel → PivotTable Analyze → Refresh All

3. Power BI Desktop → Home → Refresh → Publish
```

---

## 💡 Concepts Covered

**Data Engineering**
- Multi-source ETL with heterogeneous formats (CSV, Excel, text, SQL)
- Staging layer with data profiling and quality controls
- Idempotent pipeline design with truncate-before-load pattern
- Surrogate key strategy decoupled from business keys
- SCD Type 2 with full historical tracking
- Accumulating fact table with late-arriving data updates

**Dimensional Modelling**
- Star schema design
- Degenerate dimensions (Transaction_ID in FactSales)
- Conformed dimensions across the schema
- Composite business keys (DimShipping)

**OLAP & Cube Design**
- Measure group configuration and aggregation strategies
- User-defined attribute hierarchies
- MDX query generation via PivotTable and Power BI interactions
- OLAP operations: Roll-up, Drill-Down, Slice, Dice, Pivot

**Business Intelligence**
- Matrix visual with nested groupings
- Cascading slicer pattern via Edit Interactions
- Hierarchy-driven drill-down within a single visual
- Drill-through cross-page navigation with inherited filter context
- Live connection to SSAS from Power BI

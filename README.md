# 📊 Data Visualization Portfolio — MIS 446

> Coursework from **MIS 446 – Data Visualization** at Becamex Business School, Eastern International University (EIU), Quarter 3, 2025–2026.
> Lecturers: Mr. Nguyen Dang Minh Cuong & Mr. Nguyen Tien Phat

This repository contains two projects:

| # | Project | Type | Tools | Main output |
|---|---------|------|-------|-------------|
| 1 | [Shopify Chart Critique & Redesign](#-project-1--shopify-chart-critique--redesign-individual) | Individual | Python (Pandas, Matplotlib), Google Colab | Redesigned chart + critique report |
| 2 | [Job Market & AI Analysis Dashboard](#-project-2--job-market--ai-analysis-dashboard-group) | Group | Power BI (Power Query, DAX) | 3-page interactive dashboard |

---

## 🧑‍💻 Project 1 — Shopify Chart Critique & Redesign *(Individual)*

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/thanquengoc/Data_Visualization/blob/main/MIS_446__2232300060_Than_Que_Ngoc.ipynb)

### Objective
Critique a published chart on **Shopify's global merchant distribution (2024)** and rebuild it using data visualization principles, so the key message is understood at a glance.

### Original chart

<p align="center">
  <img src="images/individual/original_donut_chart.png" width="600" alt="Original donut chart">
  <br><em>Source: Kumar (2026), DemandSage</em>
</p>

**Author's message:** the US dominates the Shopify market (45%).

**Problems found:**

| Problem | Why it hurts understanding |
|---------|----------------------------|
| **Wrong chart type** (donut = area & angle) | People judge area poorly, so they must estimate slowly (System 2). 30% looks like half of 45% instead of two-thirds. |
| **Low data-ink ratio** | The globe and shopping-cart icons are decoration (non-data ink), which adds cognitive load. |
| **Missing labels & eye travel** | The 5% Latin America slice has no label, so viewers must match colors to text elsewhere, which overloads short-term memory. |

### Redesigned chart

<p align="center">
  <img src="images/individual/redesigned_bar_chart.png" width="750" alt="Redesigned bar chart">
</p>

**What changed and why:**

- **Length instead of area:** a bar chart allows fast, accurate comparison (pre-attentive processing).
- **Sorted from high to low:** creates a clear visual flow (Gestalt continuity).
- **Direct labels on top of each bar:** removes eye travel (Gestalt proximity).
- **Selective color:** Shopify green highlights the two regions above average, and grey pushes the rest into the background.
- **Added context:**
  - an **average line (20%)** gives a benchmark (100% ÷ 5 regions);
  - a **callout (US + EMEA = 75%)** removes mental math.
- **Decluttered:** all decorative images are removed.

**Final message:** only the **US and EMEA** exceed the 20% average, and together they account for **75%** of Shopify merchants.

### Files
| File | Description |
|------|-------------|
| [`MIS_446__2232300060_Than_Que_Ngoc.ipynb`](MIS_446__2232300060_Than_Que_Ngoc.ipynb) | Colab notebook: data setup and chart code |
| [`... (Report).pdf`](MIS%20446_%202232300060_Than%20Que%20Ngoc%20%28Report%29.pdf) | Critique report |
| [`... (Slide).pdf`](MIS%20446_%202232300060_Than%20Que%20Ngoc%20%28Slide%29.pdf) | Presentation slides |

---

## 👥 Project 2 — Job Market & AI Analysis Dashboard *(Group)*

**Team (Group C):** Than Que Ngoc · Van Vu Quynh Nhu · Tang So Han

### Business problem
Since 2024, AI and automation have rapidly changed the future of work. The dashboard answers three questions:
1. **How is the job market changing?**
2. **How is AI affecting the workforce?**
3. **How can workers adapt and stay future-proof?**

### Data
- **5 tables** in a star schema: 1 fact table (`fact_job_trends`) and 4 dimension tables (`dim_education`, `dim_industry`, `dim_job_role`, `dim_location`)
- **30,000 records** covering 639 job titles, 8 industries, 8 locations and 5 education levels
- **Key variables:**
  - salary and salary growth
  - job openings (2024 / projected 2030)
  - remote ratio
  - automation risk

### Data preparation (Power Query)
- Checked for missing values and duplicates (none found). Kept salary outliers after confirming they were real high-skill jobs.
- Removed top rows, promoted headers and removed blank rows.
- Scaled values (×1000), fixed inconsistent text formats (Capitalize Each Word + Replace Values).
- Dropped 4 redundant columns from the fact table (already stored in the dimension tables).

### Data model
<p align="center">
  <img src="images/group/data_model_star_schema.png" width="650" alt="Star schema data model">
</p>

- **Star schema** with 4 active one-to-many relationships (fact → dimensions).
- **DAX calculated column** groups experience into Entry-level (0–2 yrs), Mid-level (3–5), Senior (6–10) and Executive (11+).

### Dashboard

#### Page 1 — Market Overview
<p align="center">
  <img src="images/group/dashboard_p1_market_overview.png" width="850" alt="Dashboard page 1: Market Overview">
</p>

- Job openings grow from **151M (2024) to 190M (2030)**, an increase of **+25.8%**. Remote work makes up **46.2%** of jobs.
- **Tech** pays the most (~$102K) and **Commerce** the least (~$63K).
- **APAC** has the most openings (56M) but low salaries ($59K, 25% below the $79K global average).
- The **Americas** has fewer openings (38M) but pays $106K, 34% above the average.
- Within APAC, **Western Pacific** pays 18% above average, so large regions need sub-regional analysis.

#### Page 2 — AI Impact
<p align="center">
  <img src="images/group/dashboard_p2_ai_impact.png" width="850" alt="Dashboard page 2: AI Impact">
</p>

- The average automation risk is **51.75%**, and **36.78%** of jobs are high-risk.
- **More experience does not always mean safer.** In Finance/Legal, risk rises at senior levels (58.34%) because formulaic contract review is easy for AI. In IT/Creative, risk falls at executive level (49.25%) thanks to strategic thinking and emotional intelligence.
- **No "safe zone" for poorer countries:** the USA and India differ by only ~1% in automation risk.

#### Page 3 — Future-Proof
<p align="center">
  <img src="images/group/dashboard_p3_future_proof.png" width="850" alt="Dashboard page 3: Future-Proof">
</p>

- **Higher education means a higher salary:**
  - PhD $114K, Master's $95K, Bachelor's $77K (best ROI)
  - IT adds +$15K to +$33K at every education level.
- **PhD/Research in IT** earns the highest salary ($173K) with the lowest high-risk share (35.53%).
- **Most resilient path:** IT industry + Finance/Analyst roles + a Bachelor's degree or higher.

### Recommendations
| Students & young professionals | Businesses | Policymakers |
|---|---|---|
| Pursue IT-related degrees; blend technical skills with soft skills | Invest in AI collaboration training and employee upskilling; expand remote hiring | Speed up national reskilling programs; support moves into high-growth sectors |

### Files
| File | Description |
|------|-------------|
| [`MIS446_Group Project_ Group C.pbix`](MIS446_Group%20Project_%20Group%20C.pbix) | Power BI file (open with Power BI Desktop) |
| [`MIS446_Group Project_Group C.pdf`](MIS446_Group%20Project_Group%20C.pdf) | Presentation slides with full analysis |

---

## 🛠️ Skills demonstrated
- **Visualization principles:**
  - chart-type selection, pre-attentive attributes, Gestalt principles
  - data-ink ratio, decluttering
- **Python:** Pandas, Matplotlib (Google Colab)
- **Power BI:**
  - Power Query data cleaning, star schema modeling, DAX
  - interactive navigation (slicers, page buttons)
- **Storytelling:** turning data into insights and actionable recommendations

## 📚 References
- Kumar, N. (2026). *Shopify market share 2026 (Global data)*. DemandSage. https://www.demandsage.com/shopify-market-share/

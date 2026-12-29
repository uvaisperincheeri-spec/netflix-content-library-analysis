# Netflix Content Library Analysis (Excel)

A business analytics review of **6,234 Netflix titles** across 73 countries (2008–2020) examining the content mix, leading genres, growth trends, seasonal release patterns, and global production hubs.

![Netflix Analytics Center Dashboard](Screenshot%202026-08-25%20194756.jpg)

## Executive Summary
* **Total Titles Analyzed:** 6,234 (21 fields per title, 0 duplicates)
* **Content Mix:** 68% Movies (4,265 titles) | 32% TV Shows (1,969 titles)
* **Average Movie Runtime:** 99 minutes
* **Audience Rating:** 41% of titles are Mature (`TV-MA` / `R`)
* **Top Genres:** Dramas (1,077) and Comedies (803) account for nearly 1 in 3 titles
* **Peak Growth Year:** 2019 (2,349 titles added); 2020 reflects a partial-year data cut-off
* **Global Production:** US leads with 2,302 titles, followed by India (808) and the UK (483)

## Data Preparation
* **Deduplication:** Verified 0 duplicate rows so every title is counted once
* **Missing Values:** Tagged missing director, cast, and country fields as `Not Specified` instead of leaving blanks
* **Date Formatting:** Converted text dates (e.g., `September 9, 2019`) into real date values for year and month trend analysis
* **Multi-Value Splitting:** Split multi-country and multi-genre cells into primary values for clean comparisons

## Key Findings
1. **Movie-Heavy Library:** Movies make up more than two-thirds (68%) of the catalog, leaving room to grow episodic TV content that drives long-term retention.
2. **Drama & Comedy Rule:** Dramas and Comedies dominate, while Sci-Fi, Sports, and Romance remain under-stocked.
3. **Explosive Growth Through 2019:** Content additions rose steadily from 2014 to a peak in 2019 (2,349 additions).
4. **Seasonal Release Pushes:** December, October, and November see the largest content drops, aligned with holiday viewing demand.
5. **Concentrated Production Pipeline:** The US and India dominate content origin.

## Strategic Recommendations
* **Rebalance Toward Series:** Invest more in TV shows to build ongoing viewer habits
* **Fill Genre Gaps with AI:** Target under-represented genres (Sci-Fi, Sports, Romance) based on audience demand
* **Smart Regional Expansion:** Scale local-language originals in fast-growing markets like India and South Korea
* **Seasonal Release Engine:** Time flagship launches for Oct–Dec peak viewing months
* **Live Dashboarding & Automated Hygiene:** Move from static spreadsheets to live dashboards with automated data cleaning pipelines

## Files in This Repository
* `Netflix_Titles_Project_Data.xlsx` — Cleaned Netflix dataset and analysis workbook (6,234 records)
* `raw data execl.xlsx` — Original raw catalog export before cleaning
* `NETFLIX PROJECT PPT.pptx` — 12-slide business analytics presentation deck
* `Screenshot 2026-08-25 194756.jpg` — Netflix Analytics Center dashboard screenshot

## Tools & Skills Used
* **Microsoft Excel:** Data cleaning, deduplication, date standardization, multi-value splitting, Pivot Tables, slicers, trend analysis
* **Business Analytics:** Content strategy, KPI reporting, executive storytelling

## Author
**Mohammed Uvais P**  
[LinkedIn Profile](https://www.linkedin.com/in/mohammeduvaisp)

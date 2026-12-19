# New Hire Class Tracker

An Excel tracker I built to manage new-hire training classes across multiple sites. I type into one table, and a dashboard sorts and organizes everything else on its own, so there is nothing to move around by hand.

All data in this version is anonymized. Programs are Program A-J, sites are Site 1-3, and the class IDs are regenerated. Headcounts and dates are unchanged.

## How it works

**Class Data** is the only tab I edit. It is an Excel table (`ClassDataTable`) with one row per class:

| Column | What it holds |
|---|---|
| Class ID | `CL-YYYYMMDD-SITE-PROGRAM` |
| Start Date | first day of class |
| Site / Program | where the class runs and for which program |
| Expected HC | headcount I was told to prep for |
| Current/Final HC | headcount that actually showed up |
| Variance | final minus expected |
| Status | dropdown: Scheduled, Canceled, Moved, Completed |
| Notes | free text (split deliveries, moved dates) |

**All Classes** is read-only. It is driven by dynamic array formulas (`LET`, `FILTER`, `SORT`, `HSTACK`) that read from Class Data:

- The top block shows upcoming Scheduled classes, soonest first, labeled Today, Tomorrow, Next 7 Days, or Upcoming.
- The bottom block shows history: Completed, Canceled, Moved, and any Scheduled class whose date has passed, newest first.
- Conditional formatting colors each row by its label, and variance turns red or green.

Changing a status or letting a date pass moves the class between the two blocks automatically.

## Requirements

Excel 365 or Excel for the web. The dashboard relies on `LET`, `FILTER`, `SORT`, and `HSTACK`, which older Excel versions do not have.

## Known limitations

- The upcoming block sits in rows 5-10, above the history header. With roughly 13 or more upcoming classes it would spill into the next header and show `#SPILL!`.
- Variance is a formula in most rows, but a few are hardcoded or use a different formula style, so I would convert the whole column to one calculated column.
- Class IDs are typed by hand, so a moved class can end up reusing its original ID.
- The live version also had per-class tabs for tracking account setup (desktop, identity provider, Microsoft 365, LMS, timekeeping). I left them out here because they contain employee data.

## What I would change next

- Generate the Class ID from date, site, and program instead of typing it.
- Link the schedule to the account-setup checklist so each class has one record.
- Replace the fixed upcoming block with a layout that cannot collide with the history section.

# GradeCalc Revamped

A standalone, dependency-free static grade calculator. It does not modify your existing GitHub site.

## Run locally
Open `index.html` in a modern browser, or run `python -m http.server 8000` in this folder and visit http://localhost:8000.

## Deploy
Upload these files to a new repository or a separate branch/folder and enable GitHub Pages. No build step or backend is required.

## Included
- Multiple class profiles
- Weighted-category and total-points modes
- Categories and assignments with graded/upcoming states
- Target grade and required-score planner
- What-if projection slider
- Light/dark appearance
- Responsive desktop/mobile layout
- Browser localStorage persistence

All data remains in this browser. Weighted current grade normalizes weights over categories with completed points. Weighted projections add upcoming assignments to their matching categories. Total-points projections use graded and upcoming points. Review the assumptions against your teacher's grading policy.
# Monthly Budget Tracker FY 2026 – 2027

A static monthly budget tracker with charts. Data entered is saved in the visitor's own browser (localStorage), so it stays private to each device and is not shared between visitors.

## Publish on GitHub Pages
1. Create a new public repository on GitHub (for example `budget-tracker-2026-27`).
2. Upload `index.html`, `.nojekyll` and `README.md` to the repository root.
3. Go to **Settings → Pages**, set **Source** to *Deploy from a branch*, choose branch `main` and folder `/ (root)`, then **Save**.
4. After a minute the site is live at `https://YOUR-USERNAME.github.io/budget-tracker-2026-27/`.

## Notes
- No build step. Charts use Chart.js loaded from cdnjs, so visitors need an internet connection.
- Clearing browser data removes saved figures.

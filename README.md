# Microsoft DAAI FA26 – Support App prototype

A clickable website prototype of the MCAPS Core Support App access-request experience, built from the
"Consolidating MS FA26 High-fis" Figma file.

## What works

- **Homepage:** the **Access Request** card and the **Request Access Dashboard** (the other cards and buttons are shown but inactive).
- **Report Access (DAAI Hub):** Report Selection → Access Details → Business Justification → Review.
- **Individual Access (Datamart/ Tabular):** SFC approval check → New or Existing user → Access Details → Business Justification → Data Attestation → Review.
- **System Access (MI/SPN):** Approval Check (upload proof or mark exempt) → Access Details → Business Justification → Review.
- Submission success page, request details page, and the dashboard (My access / My requests, category filters, status filter, sorting).

## Running it

It's a single self-contained file. Open `index.html` in a browser, or serve the folder with any static host
(GitHub Pages works: Settings → Pages → Deploy from branch → `main` / root).

## Notes

- Profiles, reports, approvals and request data are sample data for the prototype.
- Submitted requests are saved in the visitor's own browser (localStorage) only.
- Icons are the Microsoft Fluent system icons from the Figma file.

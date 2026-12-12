# KVSR College Management — GitHub Pages

This is the **static GitHub Pages edition** of the KVSR College Management interface.

## Included features
- Dashboard with student and marks counts
- Add, search and delete student records
- Add and delete examination marks
- Automatic total, grade and result calculation
- Duplicate roll number, email and student/subject/semester marks checks
- Responsive layout for desktop and mobile

## Deploy on GitHub Pages
1. Create or open a GitHub repository.
2. Extract this ZIP file.
3. Upload `index.html`, `.nojekyll`, and `README.md` to the repository's **root** (not inside another folder).
4. Commit the files to the `main` branch.
5. Open the repository's **Settings → Pages**.
6. Under **Build and deployment**, choose **Deploy from a branch**.
7. Select branch `main` and folder `/(root)`, then click **Save**.
8. Wait for GitHub Pages to publish the site. Open the URL shown in Settings → Pages.

## Important data limitation
GitHub Pages only hosts static HTML, CSS and JavaScript. It does not run Django/Python and cannot connect directly to the project's SQLite database.

This edition stores records in the browser's `localStorage`:
- Data is available only in the same browser and device.
- Other administrators/users do not see the same records.
- Clearing browser site data can erase the records.
- This is a demonstration/local-browser version, not a secure multi-user college database.

For a shared production database, the app needs a backend/API and authentication hosted separately. Do not enter sensitive student information into this static demo.

## Clean package
The ZIP intentionally excludes Django source, virtual environments, `.git` history, SQLite database files, Python caches, and unrelated templates because GitHub Pages cannot execute them.

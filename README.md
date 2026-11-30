# Clinic Diary (static, GitHub Pages)

Single-page app. Patient Excel files are chosen from your own device and read in the browser. They are never uploaded.

## Deploy
1. Create a new GitHub repo and add `index.html`, `README.md` and `.gitignore`.
2. Repo **Settings → Pages → Deploy from branch → main / (root)**.
3. Open `https://<your-username>.github.io/<repo>/`.

## Use
Open the page, then pick:
- `dental_patient_log_Jun-Nov_2026.xlsx` (required)
- `paid_register_Jun-Nov_2026.xlsx` (optional cross-check)
- `patient_contacts_directory.xlsx` (optional phone numbers)

"Ask AI" needs your own Gemini API key, typed into the page each session (kept in memory only).

## Privacy
**Never commit the .xlsx files.** GitHub Pages is public. The `.gitignore` blocks them. Keep the repo free of patient data.
The page loads the SheetJS library from cdnjs, so it needs internet access.

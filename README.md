# CareFlow AI — Coordination Workspace

A responsive static front-end prototype for the CareFlow AI Intelligent Systems project.

## Run locally
Open `index.html` in a modern browser. No build step or package installation is required.

## Deploy to GitHub Pages
1. Create a GitHub repository named `CareFlow-AI`.
2. Upload the contents of this folder to the repository root (including `.github/workflows/pages.yml`).
3. In **Settings → Pages**, set the source to **GitHub Actions** if it is not selected automatically.
4. Push to `main` or run the **Deploy CareFlow AI to GitHub Pages** workflow manually.
5. The site will be published at `https://<your-username>.github.io/CareFlow-AI/`.

## Important architecture note
GitHub Pages serves static files only. This site currently runs a browser-side demonstration workflow. It does **not** call the trained Colab/scikit-learn model, Python agents, or SQLite database. To connect the real workflow, deploy a Python API separately (for example, FastAPI on a suitable host) and configure this frontend to call that API. Do not put credentials or real patient data in this static repository.

## Safety and privacy
- All patient records are fictional (`example.test`).
- No notifications are sent.
- No appointment changes are made.
- Human review is required for flagged administrative requests.
- The application does not diagnose, prescribe, triage clinically, or recommend treatment.

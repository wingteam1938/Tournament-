# Tournament Arena — Vercel Demo

This is a Vercel-compatible **front-end demo conversion** of the uploaded Tournament Arena PHP project.

## Included demo screens
- Home page and featured tournaments
- Solo / Duo / Squad tournament filters
- Tournament details and demo registration
- Demo player login and dashboard
- Simulated wallet and token top-up
- Leaderboard and rewards catalogue
- Read-only admin overview

## Deploy to GitHub + Vercel
1. Extract this ZIP on your computer.
2. Create a new GitHub repository (for example `tournament-arena-demo`).
3. Upload `index.html`, `vercel.json`, and this README to the repository root.
4. In Vercel, choose **Add New → Project**, import that GitHub repository.
5. Framework Preset: **Other**. Build Command: leave empty. Output Directory: `.`.
6. Click **Deploy**.

You can also deploy with Vercel CLI: `vercel` from this folder.

## Important limitations
The uploaded original is a PHP/MySQL application. Vercel does not execute PHP pages or provide the original MySQL database automatically. This demo therefore recreates the main user-facing flows in HTML/CSS/JavaScript and uses browser `localStorage` for demo state.

- No real registration, password authentication, database, email, uploads, support tickets, or admin permissions.
- Wallet top-ups are simulated. No UPI QR, payment gateway, or real money is involved.
- Tournament registrations and balances are saved only in the current browser.
- Demo content and player statistics are sample data.
- Do not use this demo for live paid tournaments or real payouts.

To launch the full production system with the original PHP/MySQL functionality, deploy the original PHP project to PHP hosting such as Hostinger and configure its database.

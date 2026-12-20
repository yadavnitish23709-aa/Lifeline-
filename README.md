# LifeLine - Blood Donor & Camp Manager

A website for managing blood donors, donation camps, blood stock and hospital issues.
Data is saved in Supabase (Postgres). Single file front end: `index.html` (HTML + CSS + JS together).

## Files (keep them in the repo root)
- `index.html` - the whole website (Supabase URL and anon key are already inside)
- `supabase_setup.sql` - database setup (already applied to the Nylab Supabase project; every table and function starts with `ll_`)
- `README.md` - this file

## Deploy
1. Upload the files to the GitHub repo root.
2. Import the repo in Vercel (no build settings needed - it is a static site).
3. In Supabase: Authentication > URL Configuration > set **Site URL** to your Vercel link
   (so the confirmation e-mail opens the right page).

## First login
1. Open the website > **Organiser login** > **Create account** with `yadavnitish23709@gmail.com`.
2. Confirm the e-mail, then sign in.
3. Press **Claim organiser access** once. The organiser pages open.
4. More organisers: they create an account, then add their e-mail on the **Team** page.

## What it does
- Public page: live blood stock and a "Become a donor" form (saved to the database).
- Organiser pages: Dashboard, Donors (add, edit, search, filter "can donate today", remove), Camps (create, close),
  Donate (record a donation), Blood Bank (stock, issue blood, compatible groups, adjust opening stock), Reports, Team.
- Safety rules enforced in the database: donor age 16-65 to register, 18+ to donate, haemoglobin at least 12.5 g/dL,
  90 days between donations, donations only in open camps, blood issued only if stock is available.
- CSV export for donors, donations and issues. Print-friendly reports.

## Security notes
- The anon key in `index.html` is meant to be public. Row Level Security keeps donor data visible only to organisers.
- Never put the `service_role` key in the website.

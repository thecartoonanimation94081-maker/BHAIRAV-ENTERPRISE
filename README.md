# BHAIRAV ENTERPRISE

Responsive blue-and-white starter for a multi-shop billing web app.

## Current starter
- Responsive Master Admin-style dashboard preview
- Shop list preview and add-shop modal (browser memory only)
- Navigation placeholders for invoices, stock, customers, payments and reports
- Initial Supabase multi-shop schema with Row Level Security

## Important status
This is a **starter preview**, not a finished production billing system. The current Add Shop button stores data only in the current browser session. Login, secure Master Admin shop provisioning, invoice generation, stock deduction, IMEI validation, payment records and PDF exports still need to be connected and tested.

## Run locally
1. Install Node.js LTS.
2. In this folder run `npm install`.
3. Copy `.env.example` to `.env.local` and add your Supabase project URL and anon key when the database is ready.
4. Run `npm run dev`.

## Deploy
Import this repository into Vercel. Framework preset: Vite. Build command: `npm run build`. Output directory: `dist`.

## Database safety
Review `supabase/schema.sql` before running it in a new Supabase project. Never put a Supabase service-role key in frontend code or GitHub. Master Admin account creation must be implemented in a server-side Edge Function with strict authorization. Do not enable unrestricted public shop registration.

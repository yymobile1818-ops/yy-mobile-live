# YY Mobile Live Website Starter

This is a deployable starter project for the YY Mobile online shop and internal management system.

## Included
- Next.js website shell (MMK only)
- Staff sign-in page using Supabase Auth
- Owner / Manager / Sales Staff roles in the database
- Product catalog and basic admin product entry
- Supabase schema for products, stock movements, orders, order items, cash transactions, and audit logs
- Row Level Security policies as a starting access-control layer

## Important
This is a starter implementation, **not yet a live deployed website**. No domain has been purchased or connected, no Supabase project has been provisioned, and no payment merchant account has been connected. Do not accept customer payments or store real customer data until deployment, security review, backups, and end-to-end testing are complete.

## Setup (requires owner-controlled accounts)
1. Create a Supabase project at https://supabase.com.
2. In Supabase SQL Editor, run `supabase/schema.sql`.
3. In Supabase Authentication, enable Email + Password sign-in.
4. Create the owner Auth user using `yymobile1818@gmail.com` and set a strong password privately in Supabase.
5. Run the owner role update SQL at the bottom of `supabase/schema.sql`.
6. Copy the Supabase Project URL and anon key into `.env.local` (copy `.env.example` and rename it).
7. Install Node.js 20+, then run:
   ```bash
   npm install
   npm run dev
   ```
8. Deploy the project to Vercel or another Next.js host and add the same environment variables.
9. At the domain registrar, set `yymobile.com` DNS to the hosting provider's instructions, then verify SSL.

## Production work still required
- Finish public product catalog query and product detail pages.
- Implement guest checkout through a server-side endpoint / Supabase Edge Function with stock locking and validation.
- Integrate a supported Myanmar payment gateway after YY Mobile obtains merchant approval; until then use manual transfer / COD with payment verification.
- Add IMEI/serial-level stock units and purchase/supplier workflows.
- Complete accounting reports (COGS, gross profit, expenses, receivables/payables).
- Add password reset, staff invitation workflow, rate limiting, server-side validation, audit coverage, backups, and security review.
- Verify role policy edge cases. Sales staff should not see cost price, cash ledgers, or profit reports.

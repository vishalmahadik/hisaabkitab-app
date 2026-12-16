# HisaabKitab — हर पैसे का हिसाब

An offline-first personal finance & expense tracker Android app built with **React Native, Expo, TypeScript, and Supabase**, featuring **on-device OCR receipt capture** directly from Indian UPI and bank apps.

> **Note:** Source code is kept private. You can download and test the latest Android APK from **[Releases](https://github.com/vishalmahadik/hisaabkitab-app/releases/latest/download/HisaabKitab.apk)**.

---

## Key Features
- **UPI & Bank Share Capture (On-Device OCR):** Share payment text or screenshots directly from GPay, PhonePe, Paytm, Amazon Pay, or Kotak811 into HisaabKitab to auto-fill amount, Cash In/Out, merchant name, date, and category using Google ML Kit on-device OCR.
- **Offline-First with Cloud Sync:** View balances, add/edit/delete expenses, budgets, and bills completely offline with local caching and an automatic sync queue when internet returns.
- **Custom Salary Cycles:** Supports standard calendar months as well as custom salary cycles (e.g., 10th to 9th) and arbitrary date ranges.
- **Interactive Category Donut Chart:** Inspect spending and income by category and jump straight to filtered transaction history.
- **Recurring Bills & Daily Reminders:** Track monthly recurring bills, mark occurrences paid in one tap, and schedule local daily reminder notifications.
- **In-App Update System:** Version-controlled update modal backed by Supabase (`app_config`) with release notes, snooze, skip, and mandatory update support.
- **Auth & Security:** Email/password, Google Sign-In, Guest mode, password reset, in-app account deletion, and Supabase Row Level Security (RLS).

## Tech Stack
- **Mobile:** React Native, Expo, TypeScript, React Native SVG
- **On-Device ML / Native:** Google ML Kit Text Recognition (`expo-text-extractor`), Android Share Intent (`expo-share-intent`), Local Notifications (`expo-notifications`)
- **Backend:** Supabase (Auth, PostgreSQL with RLS, Edge Functions, Storage)
- **CI/CD:** GitHub Actions automated Android APK build pipeline

## Download
- **[Download Latest Android APK](https://github.com/vishalmahadik/hisaabkitab-app/releases/latest/download/HisaabKitab.apk)**

## Source Code & Contact
The full source code is kept private. Interested in the source code, collaboration, or a demo? Reach out:
- **WhatsApp:** [+91 99758 47812](https://wa.me/919975847812)
- **GitHub:** [@vishalmahadik](https://github.com/vishalmahadik)

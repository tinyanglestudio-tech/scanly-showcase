<div align="center">

# Scanly

**Personalized Product Risk Scanner**

*Scan a product. Know your risk. Decide in seconds.*

Built by [TinyAngle Studio AI Laboratory](https://tinyangle-studio-website.vercel.app) — *Small Angles. Big Impact.*

</div>

---

## The Problem

Reading a nutrition label tells you what's in a product — not what it means **for you**. A shopper with diabetes, a nut allergy, or a low-sodium diet has to mentally cross-reference every ingredient list against their own health profile, in the aisle, in seconds. Most people give up and guess.

## The Solution

Scanly turns a barcode scan into a **personalized risk assessment**. You set up your health profile once — conditions, dietary preferences, allergies — and every product you scan is scored against *your* profile, not a generic standard.

The core experience is deliberately simple:

> **Scan → Risk Result → Scan Next Product**

And the result is designed to be understood in about two seconds:

> **Color first. Decision second. Details third.**

A clear risk color and classification appear immediately; supporting findings are there when you want to dig deeper.

> **Important:** Scanly does not determine whether a product is "safe." It provides a personalized risk assessment only, and is not medical advice.

## Key Features

- **Personal health profile** — guided onboarding for conditions, dietary preferences, and allergies
- **Fast barcode scanning** — point, scan, and get a scored result in under five seconds
- **Personalized risk score** — 0–100 score classified as LOW / MODERATE / HIGH, tuned to your profile
- **Allergen protection** — a matched allergen always surfaces as HIGH risk, regardless of score
- **Honest about unknowns** — missing product data is disclosed, never silently penalized or guessed
- **Works offline** — scans score locally and sync automatically when you're back online
- **Today's summary** — a daily dashboard of what you scanned and how it trended
- **Scan history** — searchable, filterable record of every past scan

## High-Level Architecture

```
┌─────────────────────────────┐
│      Mobile App (iOS /      │
│      Android)               │
│                             │
│  Profile · Scanner · Risk   │
│  Results · History · Sync   │
└──────────────┬──────────────┘
               │  secure API
┌──────────────▼──────────────┐
│      Managed Cloud Backend  │
│                             │
│  Auth · Product Catalog ·   │
│  Configurable Risk Rules ·  │
│  User Data (row-level       │
│  isolation)                 │
└─────────────────────────────┘
```

- Risk scoring runs **on-device** against cached rules, so results are fast and available offline.
- Risk rules are **configurable from the backend** — scoring behavior can evolve without an app release.
- Every user's data is isolated with **row-level security**; sessions are stored in the device's secure enclave.

## Technology Stack

| Layer | Technology |
|---|---|
| Mobile app | React Native (Expo) · TypeScript |
| Backend | Supabase (Auth, Postgres, Storage) |
| Offline sync | Local queue with automatic reconnect sync |

## Privacy & Security

- **Your health profile stays yours** — user data is protected by per-user access policies at the database level.
- **Secure sessions** — authentication tokens are stored in encrypted device storage.
- **No fabricated results** — if product data is incomplete, Scanly says so instead of inventing a score.

## Roadmap

- [ ] Open product database integration for broad barcode coverage
- [ ] Label photo scanning with server-side text extraction
- [ ] Professionally reviewed risk thresholds
- [ ] Household profiles (scan for your family, not just yourself)

## FAQ

**Is Scanly medical advice?**
No. Scanly provides informational, personalized risk assessments to support faster decisions. Always consult a qualified professional for medical or dietary guidance.

**Does Scanly work without internet?**
Yes. Scans are scored on-device and synced automatically when you reconnect.

**Where is my data stored?**
In a secured cloud backend with per-user isolation. Your profile is never shared or sold.

## Contact

**TinyAngle Studio AI Laboratory**
📧 tinyanglestudio@gmail.com

---

<div align="center">

© 2026 TinyAngle Studio AI Laboratory · *Small Angles. Big Impact.*

This repository is a public product showcase. The Scanly application source code is proprietary and maintained in a private repository.

</div>

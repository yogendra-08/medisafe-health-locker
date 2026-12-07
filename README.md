# MediSafe - AI-Powered Health Record Locker

[![Live Demo](https://img.shields.io/badge/Live-Demo-2563eb?style=for-the-badge)](https://medisafe-locker.netlify.app/)
[![Next.js](https://img.shields.io/badge/Next.js-15.3.3-black?style=for-the-badge&logo=next.js)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-18-blue?style=for-the-badge&logo=react)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-blue?style=for-the-badge&logo=typescript)](https://www.typescriptlang.org/)
[![Firebase](https://img.shields.io/badge/Firebase-orange?style=for-the-badge&logo=firebase)](https://firebase.google.com/)
[![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?style=for-the-badge&logo=supabase)](https://supabase.com/)

MediSafe is a secure, responsive health document vault for organizing medical records, understanding reports with AI, and sharing selected information when it matters most.

> MediSafe was the winning project at SuPrathon 2K25.

<p align="center">
  <img src="winners.jpg" alt="MediSafe Team - SuPrathon 2K25 Winners" width="700" />
</p>

---

## Overview

Users can upload medical documents, extract text using OCR, generate AI summaries and tags, ask questions about their records, create an emergency profile, and share documents through controlled links or QR codes.

The application is built with Next.js App Router, Firebase, Supabase, Genkit, and Google Gemini.

---

## Key Features

- **Document management:** Upload, organize, search, view, and delete medical documents.
- **OCR text extraction:** Extract text from images locally with Tesseract.js.
- **AI document analysis:** Generate summaries, suggested tags, and neutral health observations with Gemini through Genkit.
- **Health assistant:** Ask natural-language questions about uploaded health documents.
- **Secure sharing:** Create time-limited share links with view-count limits and access logs.
- **Emergency profile:** Store blood group, allergies, and emergency contact details.
- **Emergency QR code:** Provide essential information through a public emergency profile page.
- **Authentication:** Register and sign in with Firebase Authentication.
- **Progressive Web App:** Install MediSafe and use it with a native-app-like experience.
- **Responsive interface:** Use the application across desktop, tablet, and mobile devices.

---

## Technology Stack

| Area | Technology |
|---|---|
| Framework | Next.js 15, React 18 |
| Language | TypeScript |
| Styling | Tailwind CSS |
| UI Components | Radix UI and shadcn/ui |
| Authentication | Firebase Authentication |
| Database | Firebase Firestore and Supabase Postgres |
| File Storage | Supabase Storage |
| AI and Workflows | Google Genkit and Gemini |
| OCR | Tesseract.js |
| PWA | next-pwa |
| QR Codes | qrcode.react |
| Charts | Recharts |

---

## Application Structure

```text
medisafe-health-locker/
├── src/
│   ├── ai/
│   │   └── flows/          # Genkit AI workflows
│   ├── app/                # Next.js routes and pages
│   ├── components/         # Shared and feature components
│   ├── context/            # Authentication context
│   ├── hooks/              # Reusable React hooks
│   ├── lib/                # Firebase, Supabase, and utility code
│   └── types/              # Shared TypeScript types
├── public/
│   ├── icons/              # PWA application icons
│   └── manifest.webmanifest
├── docs/                   # Additional project documentation
├── firestore.rules         # Firestore security rules
├── storage.rules           # Firebase Storage security rules
└── apphosting.yaml         # Firebase App Hosting configuration
```

---

## Getting Started

### Prerequisites

- Node.js 18 or later
- npm
- A Firebase project
- A Supabase project
- A Google AI API key for Gemini

### 1. Clone and Install

```bash
git clone https://github.com/yogendra-08/medisafe-health-locker.git
cd medisafe-health-locker
npm install
```

### 2. Configure Firebase

1. Create a Firebase project.
2. Enable **Email/Password** authentication.
3. Create a Firestore database.
4. Register a web application.
5. Copy the Firebase web configuration values.

The application uses the following Firestore collections:

- `profiles`
- `documents`
- `shareLinks`

Deploy the included rules before running with real users:

```bash
firebase deploy --only firestore:rules
```

### 3. Configure Supabase

Create a Supabase Storage bucket named `uploads` and make sure it is public if public file URLs are required. The upload flow also expects a Postgres table named `documents` with fields compatible with:

```text
user_id
file_name
tags
summary
file_url
file_content
uploaded_at
```

### 4. Configure Environment Variables

Create `.env.local` in the project root:

```dotenv
# Firebase
NEXT_PUBLIC_FIREBASE_API_KEY=your_firebase_api_key
NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN=your_project.firebaseapp.com
NEXT_PUBLIC_FIREBASE_PROJECT_ID=your_project_id
NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET=your_project.firebasestorage.app
NEXT_PUBLIC_FIREBASE_MESSAGING_SENDER_ID=your_messaging_sender_id
NEXT_PUBLIC_FIREBASE_APP_ID=your_app_id

# Supabase
NEXT_PUBLIC_SUPABASE_URL=your_supabase_project_url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key
NEXT_PUBLIC_SUPABASE_SERVICE_KEY=your_supabase_service_role_key

# Google Genkit / Gemini
GOOGLE_GENAI_API_KEY=your_google_ai_api_key

# Optional local UI testing
NEXT_PUBLIC_BYPASS_AUTH=false
```

### 5. Run the Application

```bash
npm run dev
```

The application will be available at `http://localhost:9002`.

### Optional: Run Genkit Locally

```bash
npm run genkit:dev
```

For continuous development of the Genkit flows:

```bash
npm run genkit:watch
```

---

## Available Scripts

| Command | Description |
|---|---|
| `npm run dev` | Start the Next.js development server on port 9002 |
| `npm run build` | Create a production build |
| `npm start` | Start the production server |
| `npm run typecheck` | Run TypeScript type checking |
| `npm run lint` | Run the Next.js lint command |
| `npm run genkit:dev` | Start local Genkit development |
| `npm run genkit:watch` | Start Genkit in watch mode |

---

## Data and Sharing Flow

1. Firebase Authentication identifies the user.
2. Supabase Storage stores the uploaded file.
3. Supabase Postgres and/or Firestore stores document metadata.
4. Tesseract.js extracts text in the browser.
5. Genkit sends the extracted content to Gemini for summary and tag generation.
6. Firestore records share links and access constraints.
7. Public share or emergency routes read only the information required for that view.

---

## Security Notes

Medical documents and emergency information require strong production controls.

- Keep Firebase and Supabase security rules aligned with the application's real access requirements.
- Do not expose a Supabase service-role key through `NEXT_PUBLIC_*` variables in a deployed application.
- The current upload implementation uses `NEXT_PUBLIC_SUPABASE_SERVICE_KEY` to access Supabase from the browser. This key should be moved behind an authenticated server-side API route and replaced with user-scoped Supabase policies before production use.
- AI observations are informational only and must not be presented as medical advice.
- Public emergency profiles and shared documents should be reviewed for the minimum data exposed.
- Never commit `.env.local`, API keys, credentials, or private user data.

---

## Demo Authentication

Set `NEXT_PUBLIC_BYPASS_AUTH=true` for a mock local testing session. This bypasses Firebase login and uses mock data for UI development. It is not suitable for deployment or production testing.

---

## Free-Tier and Demo Limitations

The live demo depends on externally hosted Firebase, Supabase, and Google AI resources. Quota limits, service outages, or expired credentials may temporarily interrupt login, uploads, analysis, or storage.

---

## Roadmap

- Move privileged storage operations behind server-side APIs
- Enforce row-level and storage security policies
- Improve full-text document search
- Add automated tests
- Add document encryption at rest
- Add provider and family access controls
- Add audit-export tools
- Expand localization

---

## Contributing

Contributions are welcome.

1. Fork the repository.
2. Create a descriptive feature branch.
3. Make focused, well-tested changes.
4. Update documentation when behavior or setup changes.
5. Open a pull request.

---

## Live Application

[https://medisafe-locker.netlify.app/](https://medisafe-locker.netlify.app/)

---

## Disclaimer

MediSafe is a document-management and informational application. It does not replace professional medical advice, diagnosis, or emergency services. Always consult a qualified healthcare professional for medical concerns.

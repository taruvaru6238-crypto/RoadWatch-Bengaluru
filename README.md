# RoadWatch-Bengaluru
# RoadWatch Bengaluru — Setup Guide

## 🚀 Quick Start (Demo Mode)
Open `index.html` in a browser — it runs in **demo mode** with sample data right away. No Firebase needed.

---

## 🔥 Firebase Setup (for real users & data)

### 1. Create a Firebase Project
1. Go to [console.firebase.google.com](https://console.firebase.google.com)
2. Click **Add project** → name it (e.g. `roadwatch-bengaluru`)
3. Disable Google Analytics if you don't need it → **Create project**

### 2. Enable Authentication
- Left sidebar → **Authentication** → **Get started**
- Enable **Email/Password** and **Google** sign-in providers

### 3. Create Firestore Database
- Left sidebar → **Firestore Database** → **Create database**
- Choose **Production mode** → select a region (e.g. `asia-south1` for India)
- After creation, go to **Rules** tab and paste:

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /reports/{report} {
      allow read: if true;
      allow write: if request.auth != null;
    }
  }
}
```

### 4. Enable Storage (for photo uploads)
- Left sidebar → **Storage** → **Get started**
- Choose region → go to **Rules** tab and paste:

```
rules_version = '2';
service firebase.storage {
  match /b/{bucket}/o {
    match /photos/{photo} {
      allow read: if true;
      allow write: if request.auth != null;
    }
  }
}
```

### 5. Get Your Config
- Project settings (gear icon) → **General** → scroll down to **Your apps**
- Click **</>** (Web app) → register → copy the `firebaseConfig` object

### 6. Paste Config into index.html
Find this section in `index.html` and replace with your values:

```js
const FIREBASE_CONFIG = {
  apiKey:            "YOUR_API_KEY",
  authDomain:        "YOUR_PROJECT.firebaseapp.com",
  projectId:         "YOUR_PROJECT_ID",
  storageBucket:     "YOUR_PROJECT.appspot.com",
  messagingSenderId: "YOUR_SENDER_ID",
  appId:             "YOUR_APP_ID"
};
```

---

## 🌐 Deploy (Free)
- **Firebase Hosting**: `npm i -g firebase-tools` → `firebase login` → `firebase init hosting` → `firebase deploy`
- **GitHub Pages**: Push to a repo, enable Pages from Settings
- **Netlify**: Drag and drop the folder at netlify.com

---

## ✨ Features
- Interactive dark map centered on Bengaluru (CartoDB dark tiles)
- Report 6 issue types: Pothole, Traffic, Accident, Flooding, Roadwork, Other
- 3-level severity with colored pin markers (🔴🟡🟢)
- Filter by type and severity with live count updates
- GPS + map-click location picker
- Photo upload attached to reports
- Google + Email/Password Firebase auth
- Real-time Firestore listener (new reports appear instantly)
- 30-second auto-refresh ring timer
- Responsive for mobile and desktop

---

## 📁 File Structure
```
bengaluru-road-map/
├── index.html   ← Everything in one file (self-contained)
└── README.md    ← This file
```

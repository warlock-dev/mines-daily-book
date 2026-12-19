# Mines daily book

Mobile-first daily book for a stone mine: trips, diesel, expenses, blasting invoices, daily rates, advances and dues, the Monday settlement, PDF reports and a change log.

Data is stored in **Firebase Firestore** and syncs in real time between phones. Access is by shared passcode (owner / manager / staff, 4-8 digits each).

## Setup
1. Paste your Firebase web config into `FIREBASE_CONFIG` near the top of `index.html`.
2. Firebase console -> Authentication -> Sign-in method -> enable **Anonymous**.
3. Firestore -> Rules -> paste `firestore.rules` -> Publish.
4. Firestore -> Data -> create collection `secrets`, document ID `pins`, three **string** fields: `owner`, `manager`, `staff` (the passcodes).
5. Open the site, enter your name and the owner passcode. The book is created on first owner sign-in.

To change a passcode, edit it in `secrets/pins`. Devices using the old one are asked for the new one.

# KsheeraSagara

KsheeraSagara is a Kotlin Android dairy profit/loss management app for farmers. It uses MVVM, Room, LiveData, Repository classes, Material XML layouts, Firebase Authentication hooks, MPAndroidChart, RecyclerView lists, PDF/image export helpers, and offline-first local storage.

## Open in Android Studio

1. Open this folder in Android Studio.
2. Let Android Studio sync Gradle.
3. Add your Firebase `google-services.json` to `app/` if you want real email/password authentication.
4. Enable Email/Password sign-in in Firebase Console.
5. Run the `app` configuration on API 24 or newer.

The project intentionally does not apply the Google Services Gradle plugin so it can compile before Firebase credentials are added. When Firebase is not configured, login and registration fall back to a local offline session so the app remains usable for demos and local testing. Add Firebase credentials for production sign-in.

## Main Modules

- `data`: Room entities, DAO, database singleton, repositories.
- `ui`: Activities, fragments, adapters, and ViewModels.
- `util`: Date, currency, validation, chart, and export helpers.

## Features

- Splash screen with dairy-themed logo animation.
- Email/password login and registration.
- Dashboard cards for daily income, expenses, profit, and monthly status.
- Income, expense, cow-wise, profit, analytics, and monthly summary screens.
- Room-backed offline records.
- Pie chart and bar chart analytics with MPAndroidChart.
- PDF and image export utility for monthly summaries.
- Material Design styling and dark mode resources.

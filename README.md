# Employee Tracking App

<p align="center">
  <img src="https://img.shields.io/badge/Flutter-%5E3.10.4-blue.svg" alt="Flutter">
  <img src="https://img.shields.io/badge/State_Management-BLoC/Cubit-blueviolet.svg" alt="BLoC">
  <img src="https://img.shields.io/badge/Architecture-Clean_%2B_MVI-brightgreen.svg" alt="Clean Architecture">
  <img src="https://img.shields.io/badge/Database-Supabase-green.svg" alt="Supabase">
</p>

## 📖 1. Project Overview

The **Employee Tracking App** is a powerful, enterprise-grade Flutter application designed to simplify workforce management. It enables employees to securely check in and out, manage leave requests, review their shift schedules, and access profile information—all from a localized, user-friendly interface. Designed with background location tracking and offline capabilities, this app ensures reliable tracking even in challenging network conditions.

---

## 🛠 2. Tech Stack

- **Framework:** Flutter (`^3.10.4`)
- **State Management:** BLoC & Cubit (implementing the **MVI** pattern)
- **Dependency Injection:** `get_it` + `injectable`
- **Routing:** `go_router` for robust and declarative navigation
- **Backend & Remote DB:** Supabase (`supabase_flutter`)
- **Local DB & Caching:** ObjectBox (`objectbox`)
- **Secure Storage:** `flutter_secure_storage`
- **Location & Maps:** `geolocator`, `google_maps_flutter`, `flutter_background_service`
- **UI & Layout:** `flutter_screenutil` for responsive design
- **Networking:** HTTP & Supabase RPCs
- **Internationalization:** `flutter_intl`

---

## 📐 3. Architecture

The project strictly follows **Clean Architecture** patterns coupled with the **Model-View-Intent (MVI)** approach to ensure maximum scalability and testability.

- **Domain Layer:** Pure Dart. Contains core `Entities`, `UseCases`, and `Repository Interfaces`. It depends on nothing.
- **Data Layer:** Contains `Models` (with JSON serialization), `Repository Implementations`, and `DataSources` (Local via ObjectBox & Remote via Supabase RPCs).
- **Presentation Layer:** Handles UI and state. Built using Screens and Sections. Logic is encapsulated within `ViewModels` (Cubits) that process `Events` (Intents) and emit a single, immutable `State` mapped via `copyWith`.
- **Core Layer:** Shared resources, Dependency Injection (`di.dart`), Theme management, Extensions, and Application Router (`AppRouter`).

---

## ✨ 4. Features

- 🔐 **Secure Authentication:** User registration, login, and token management.
- 📍 **Attendance Tracking:** Real-time Check-In/Check-Out with background location service support.
- 🏖️ **Leave Requests:** Seamlessly submit, review, and track the status of leave requests.
- 🕒 **Shift Management:** Easy access to scheduled shifts and work hours.
- 👤 **Profile Management:** View user details, settings, and update preferences.
- 🌍 **Localization:** Multi-language capabilities out-of-the-box (`ar`, `en`).
- 📡 **Offline Support:** Local caching mechanism ensuring core functionalities remain available offline.

---

## 📂 5. Folder Structure

```text
lib/
├── core/             # Shared logic: DI, Extensions, Network, Theme, Utils, Router
├── data/             # Implementations: Models, DataSource Impl, Repository Impl
├── domain/           # Core Logic: Entities, Use Cases, Repository Contracts
├── presentation/     # UI & ViewModels (MVI Cubits)
│   ├── attendance/
│   ├── auth/
│   ├── home/
│   ├── leave_requests/
│   ├── login/
│   ├── profile/
│   ├── register/
│   ├── shift/
│   └── splash/
├── generated/        # Auto-generated localization files
├── l10n/             # .arb translation files
└── main.dart         # Application entry point
```

---

## 🚀 6. How to Run the Project

### Prerequisites

- Flutter SDK (Version `>=3.10.4`)
- Dart SDK
- Supabase Project & Credentials

### Steps

1. **Clone the repository:**
   ```bash
   git clone https://github.com/yourusername/traking_app_user.git
   cd traking_app_user
   ```

2. **Install Dependencies:**
   ```bash
   flutter pub get
   ```

3. **Code Generation:**
   Generate crucial files for Dependency Injection, ObjectBox Models, and JSON Serialization:
   ```bash
   dart run build_runner build --delete-conflicting-outputs
   ```

4. **Environment Setup:**
   Ensure your Supabase keys are configured in the `ConstKeys` class or `.env` file before running the application.

5. **Run the App:**
   ```bash
   flutter run
   ```

---

## 📱 7. Screenshots Section

Here is a look at the various screens and features of the Employee Tracking App:

### Authentication
| Login | Registration |
|:---:|:---:|
| <img src="screenshots/login.png" width="200" alt="Login"> | <img src="screenshots/register.gif" width="200" alt="Register"> |

### Core Features
| Home Screen | Shift Management | Profile & Language |
|:---:|:---:|:---:|
| <img src="screenshots/home.png" width="200" alt="Home"> | <img src="screenshots/shift_management.png" width="200" alt="Shift Management"> | <img src="screenshots/profile.png" width="200" alt="Profile"><br><br><img src="screenshots/language_feature.gif" width="200" alt="Language Settings"> |

### Other Functionalities
| Leave Requests |
|:---:|
| <img src="screenshots/leave_requests.gif" width="200" alt="Leave Requests"> |

---

## 👨‍💻 Contributors
* [Youssef Mohamed](https://github.com/youssefmdev22)
* [Moaz Osama](https://github.com/moazosama1)
* [Mohamed Hossam El-Bably](https://github.com/Bablu521)

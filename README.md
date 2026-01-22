# ✨ Tic-Tac-Toe Flutter ✨

<p align="center">
  <a href="https://flutter.dev">
    <img src="https://img.shields.io/badge/Made%20with-Flutter-02569B?style=for-the-badge&logo=flutter" alt="Made with Flutter">
  </a>
  <a href="https://opensource.org/licenses/MIT">
    <img src="https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge" alt="License: MIT">
  </a>
  <a href="https://github.com/[your-username]/[your-repo-name]">
    <img src="https://img.shields.io/github/stars/[your-username]/[your-repo-name]?style=for-the-badge&logo=github&color=violet" alt="GitHub stars">
  </a>
</p>

<p align="center">
  <b>Rediscover the classic game of Tic-Tac-Toe with a modern, sleek, and fun interface.</b>
</p>
<br>

This project is a complete UI/UX implementation of a Tic-Tac-Toe game, built entirely with Flutter. It showcases a rich user interface with multiple screens, custom assets, and two engaging gameplay modes.

## 🚀 Features

- [x] **Splash Screen:** A beautiful and branded entry point.
- [x] **Login Page:** A clean and simple user authentication form (UI only).
- [x] **Two Game Modes:**
  - **✏️ Tap & Play:** The classic Tic-Tac-Toe experience on an interactive grid.
  - **🎨 Draw & Play:** A creative free-form canvas to draw the game board and moves.
- [x] **Randomized Player Avatars:** Fun and engaging profiles assigned randomly for each game.
- [x] **Modern Theming:** A sleek dark theme with vibrant, playful accent colors.
- [x] **Responsive UI:** Adapts well to different screen sizes.

## 💻 Tech Stack & Tools

- **Flutter:** For building the cross-platform application.
- **Dart:** The programming language used.
- **Google Fonts:** For beautiful and consistent typography.
- **Visual Studio Code:** As the primary code editor.

## 🛠️ How to Get Started

To get a local copy up and running, follow these simple steps.

### Prerequisites

- You must have the [Flutter SDK](https://flutter.dev/docs/get-started/install) installed.
- An IDE like VS Code or Android Studio.


## 📂 Project Structure

A clean and scalable structure is used to organize the application files. All the core logic and UI code resides within the `lib` directory.

```sh
tic_tac_toe_app/
│
├── 📁 assets/                # Contains all static assets like images, fonts, etc.
│   └── 🖼️ images/
│       ├── shrek.png
│       ├── anime_girl.png
│       ├── duck.png
│       └── ... (and other profile images)
│
├── 📁 lib/                   # The heart of the app, contains all Dart source code.
│   │
│   ├── 📱 main.dart          # App entry point, theme configuration, and routes.
│   │
│   └── 📁 screens/           # Contains all the individual UI screens.
│       ├──  splash_screen.dart
│       ├── login_screen.dart
│       ├── welcome_screen.dart
│       ├── mode_selection_screen.dart
│       ├── tap_play_screen.dart
│       └── draw_play_screen.dart
│
├── 📁 android/               # Android-specific project files.
├── 📁 ios/                   # iOS-specific project files.
├── 📁 web/                   # Web-specific project files.
├── 📁 test/                  # Contains all automated tests.
│
├── 📄 .gitignore             # Tells Git which files to ignore.
├── 📄 pubspec.yaml           # Project metadata and dependencies (the "manifest").
└── 📄 README.md               # The file you are reading now.
```

This structure separates the UI (`screens`), assets (`assets`), and core logic (`main.dart`), making the project easy to navigate and maintain.

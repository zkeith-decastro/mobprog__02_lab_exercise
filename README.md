# catalog_app

A new Flutter project.

## Getting Started

This project is a starting point for a Flutter application.

A few resources to get you started if this is your first Flutter project:

- [Learn Flutter](https://docs.flutter.dev/get-started/learn-flutter)
- [Write your first Flutter app](https://docs.flutter.dev/get-started/codelab)
- [Flutter learning resources](https://docs.flutter.dev/reference/learning-resources)

For help getting started with Flutter development, view the
[online documentation](https://docs.flutter.dev/), which offers tutorials,
samples, guidance on mobile development, and a full API reference.

## Layout and Breakpoints Note
I used `LayoutBuilder` so the app adjusts cleanly depending on how wide the screen is. When the window is under 600 pixels wide, items show up as a simple single-column list so they are easy to scroll through on smaller screens. Between 600 and 839 pixels wide, it uses a two-column grid, and at 840 pixels or wider it expands to three columns so the cards do not look stretched on wide screens. Tapping any item opens its detail page, and there is a button in the top bar to switch between light and dark mode, along with `semanticLabel` attributes and tooltips for accessibility.
# Inkan-
App social 
Flutter
2
3 A modern Flutter-based mobile application utilizing the latest mobile development technologies and tools for building responsive cross-platform applications.
4
5 ##
Prerequisites
6
1. ﻿﻿﻿﻿Flutter SDK (^3.38.4)
2. ﻿﻿﻿﻿Dart SDK
3. ﻿﻿﻿﻿Android Studio / VS Code with Flutter extensions
4. ﻿﻿﻿﻿﻿Android SDK / Xcode (for is development)
11
12 ## X Installation
13
14 1. Install dependencies:
15 '''bash
16 flutter pub get
17 "
18
19 2. Run the application:
20 '''bash
21 flutter run
22、、、
23
24 ## • Project  24 ##
Project Structure
25
26 '''
27 flutter _app/
28 - android/
#
Android-specific configuration
29 ios/
#
iOS-specific configuration
1. ﻿﻿﻿﻿﻿lib/
2. ﻿﻿﻿﻿core/
# Core
utilities and services
32 — utils/
# Utility
classes
33 — presentation/
# UI screens
and widgets
1. ﻿﻿﻿﻿﻿| — splash_screen/ # Splash screen implementation
2. ﻿﻿﻿﻿﻿routes/
3. Application routing
36 — theme/
# Theme
configuration
37 | widgets/
# Reusable
UI components
38 — main.dart
Application entry point
39 — assets/
# Static
assets (images, fonts, etc.)
40 | pubspec.yaml
# Project
dependencies and configuration
41 — README.md
# Project 42"'
43
44##
45
Adding Routes
46 To add new routes to the
application, update the 'lib/routes/ app_routes. dart' file:
47
48 '''dart
49 import 'package: flutter/material. dart';
50 import 'package:package_name/ presentation/home_screen/home_screen. dart';
51
52 class AppRoutes {
53
\ static const String initial = '/';
54
static const String home = '/home';
55
56
static Map<String, WidgetBuilder> routes = ‹
initial: (context) = const
SplashScreen (),
home: (context) => const
HomeScreen (),
/ Add more routes as 65
Theming
66 This project includes a comprehensive theming system with both light and dark themes:
67
68 ''' dart
1. ﻿﻿﻿﻿/ Access the current theme
2. ﻿﻿﻿ThemeData theme = Theme.of(context);
71
72 // Use theme colors
73 Color primaryColor = theme.
colorScheme.primary;
74、、、
75
1. ﻿﻿﻿The theme configuration includes:
2. ﻿﻿﻿﻿﻿Color schemes for light and dark modes
3. ﻿﻿﻿﻿﻿Typography styles
4. ﻿﻿﻿﻿﻿Button themes
5. ﻿﻿﻿﻿﻿Input decoration themes
6. ﻿﻿﻿﻿﻿Card and dialog themes
82
83## • Responsive Design
84
85 The app is built with responsive design using the Sizer package:
86
87 '''dart
88 // Example of responsive sizing
89 Container (
90 wicth: 50.w. // 509 of screen // Example of responsive sizing
89 Container(
90
width: 50.w,
1 50% of screen width
91
height: 20.h, // 20% of screen height
92
child: Text('Responsive
Container'),
93 )
94 '
95 ##
Deployment
96
97 Build the application for production:
98
99 '''bash
100 # For Android
101 flutter build apk —-release
102
103 # For ios
104 flutter build ios --release
105 '
106
107 ## J Acknowledgments
1. 🎛🎛🎛🎛🎛🎛Built with [Rocket.new](https:// rocket🎛🎛🎛🎛🎛🎛109 - Powered by [Flutter](https:// flutter.dev) & [Dart](https:/🎛🎛🎛🎛🎛🎛 dev)
110 - Styled with Material Desi

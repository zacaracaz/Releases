# Changelog

## 0.1.10 - 2026-12-23

- Publish TripTrivia Android 3.3.4 disabling voice barge-in by default so `GoogleTTSRecognitionService` never chimes over host speech or self-hears (tap-to-interrupt remains always active).

## 0.1.9 - 2026-12-23

- Publish TripTrivia Android 3.3.3 fixing `GoogleTTSRecognitionService` self-cancelling on Fold 8 by ignoring transient audio focus loss from our own speech recognizer.

## 0.1.8 - 2026-12-23

- Publish TripTrivia Android 3.3.2 fixing hands-free microphone recognition on Samsung Fold 8 and adding a live Home mic status pill.

## 0.1.7 - 2026-12-23

- Publish TripTrivia Android 3.3.0 with over-the-air Content & Recordings downloader (all Ella & Cooper AU recordings, questions, and prompts without updating the APK).

## 0.1.6 - 2026-10-05

- Align Portal catalogue with ChronoView Admin; clearly mark signing pending and withhold unverified APK download metadata.


All notable changes to Releases are documented here.

## [0.1.5] - 2026-10-01

### Changed

- Publish the signed ChronoView Android 1.4.5 APK and advertise it in the EpicEncore Portal update manifest.

## [0.1.4] - 2026-09-30

### Changed

- Promote TripTrivia 0.8.3 with the app update check running before optional audio syncing.

## [0.1.3] - 2026-09-30

### Changed

- List the TripTrivia 0.8.2 Android APK with the repaired in-app updater and verified checksum.

## [0.1.2] - 2026-09-30

### Changed

- Add the signed TripTrivia 0.8.1 Android APK to the catalogue with its exact download URL and checksum.

## [0.1.1] - 2026-09-22

### Security

- Escape HTML attributes, restrict release-state classes and only link to EpicEncore's HTTPS GitHub Release URLs.
- Move the catalogue script into a local file so the CSP no longer permits inline JavaScript.

### Fixed

- Label release-page placeholders accurately and allow the existing Google Fonts stylesheet and font resources in the CSP.
- Wrap long checksums within narrow download cards to prevent horizontal overflow on phones.

## [0.1.0] - 2026-09-21

### Added

- Added portable EpicEncore project instructions, versioning, and release safeguards.

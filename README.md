# chronopop

**A focus timer I built for myself — published, but not finished the way I wanted.**

## Why I built this

I wanted a pomodoro/focus app that I would actually *like* using — not another bare countdown timer. But I never finished it to the standard I wanted, so it sits at v1.0 rather than where I'd take it. The idea I keep coming back to: **one focus timer that's the same everywhere** — the same sessions, the same feel, whether I'm working on Windows, Linux, or a Mac. That's the version I'd rebuild from scratch someday.

## What it does (v1.0, as shipped)

- **Focus sessions** — timed focus blocks with focus-session audio.
- **Reliable alarms** — exact + scheduled alarms that survive reboots (`USE_EXACT_ALARM`, `SCHEDULE_EXACT_ALARM`, `RECEIVE_BOOT_COMPLETED`).
- **Cross-platform mobile** — one Expo/React Native codebase for iOS and Android (`com.chronopop.app`).
- **Sync** — Convex backend.
- **Calm dark UI** — Catppuccin-style theme (deep `#1e1e2e`, mauve `#cba6f7`).

## Tech stack

- **App:** Expo / React Native (iOS + Android), TypeScript
- **Backend:** Convex
- **Alarms/notifications:** expo-notifications, exact-alarm scheduling
- **Build:** EAS / native builds (`EXPO_BUILD_GUIDE.md`, `PLAYSTORE_PUBLISH.md`)

## Quick start

```bash
npm install
npx convex dev
npm run ios        # or: npm run android
```

## Status

**v1.0.0 — published (Play Store), but unfinished by my own standards.** Privacy policy in `PRIVACY_POLICY.md`. The desktop/cross-platform rebuild (Windows · Linux · macOS · mobile, one consistent experience) is the idea I'd revisit.

---
*Built with agentic coding tools.*
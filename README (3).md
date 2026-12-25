<!-- Animated Header Wave -->
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,55:112a20,100:3ddc84&height=115&section=header&animation=fadeIn" width="100%" alt="MOME Animated Banner" />
</p>

<p align="center">
  <img width="120" height="120" alt="MOME App Icon" src="https://github.com/user-attachments/assets/a3806d60-ffe9-4a04-9176-34a437b40563" />
</p>

<h1 align="center">MOME</h1>

<!-- Animated Typing Tagline -->
<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Inter&weight=600&size=20&duration=2600&pause=1100&color=3DDC84&center=true&vCenter=true&width=680&height=42&lines=Native+Android+media+streaming+%26+catalog+app.;Movies%2C+Series%2C+Anime+%26+Live+TV+in+one+place.;Built+with+Kotlin%2C+Jetpack+Compose+%26+Media3.;4K+Playback+%E2%80%A2+Subtitles+%E2%80%A2+Cast+%E2%80%A2+Downloads" alt="MOME Animated Tagline" />
</p>

<p align="center">
  <strong>A modern, native Android media streaming &amp; catalog app built with Kotlin and Jetpack Compose.</strong>
</p>

<p align="center">
  <a href="https://mome-movies.vercel.app/">
    <img src="https://img.shields.io/badge/Download-MOME-3DDC84?style=for-the-badge&logo=android&logoColor=white" alt="Download MOME" />
  </a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Platform-Android-3DDC84?style=flat-square&logo=android&logoColor=white" alt="Platform Android" />
  <img src="https://img.shields.io/badge/Version-1.0.4%20(2010)-111111?style=flat-square" alt="Version 1.0.4 (2010)" />
  <img src="https://img.shields.io/badge/Min%20SDK-24-blue?style=flat-square" alt="Min SDK 24" />
  <img src="https://img.shields.io/badge/Target%20SDK-35-0A84FF?style=flat-square" alt="Target SDK 35" />
  <img src="https://img.shields.io/badge/License-MIT-brightgreen?style=flat-square" alt="MIT License" />
</p>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=rect&color=0:0d1117,50:3ddc84,100:0d1117&height=2&animation=twinkling" width="85%" alt="Animated Divider" />
</p>

## Screenshots

| Profile System | Home |
| :---: | :---: |
| <img src="screenshots/profile.jpg" width="340" alt="MOME Profile System" /> | <img src="screenshots/mome.jpg" width="340" alt="MOME Home Screen" /> |

| Show Details | Series &amp; Episodes |
| :---: | :---: |
| <img src="screenshots/show.jpg" width="340" alt="MOME Show Details" /> | <img src="screenshots/series.jpg" width="340" alt="MOME Series and Episodes" /> |

| Anime Home | 4K Streaming |
| :---: | :---: |
| <img src="screenshots/anime.jpg" width="340" alt="MOME Anime Home" /> | <img src="screenshots/4k.jpg" width="340" alt="MOME 4K Streaming Player" /> |

| Browse by Category | Support MOME |
| :---: | :---: |
| <img src="screenshots/catagory.jpg" width="340" alt="MOME Browse by Category" /> | <img src="screenshots/support.jpg" width="340" alt="Support MOME" /> |

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=rect&color=0:0d1117,50:3ddc84,100:0d1117&height=2&animation=twinkling" width="85%" alt="Animated Divider" />
</p>

## What's New

- **Live TV &amp; Free HLS Stability** — Faster live-edge startup, chunkless HLS playback, automatic mirror fallback, VLC-compatible user-agent handling for blocked streams, shorter timeouts, and a buffering watchdog so channels recover smoothly instead of loading forever.
- **Keep Screen On While Streaming** — Keeps your display awake automatically during resolving, buffering, and playback across Movies, Series, Anime, Live TV, and trailers (respecting the **Keep screen on** preference in Settings).
- **Frosted Header &amp; Navbar Blur on Every Android Version** — Scroll-reactive transparent-to-frosted top bar and blurred bottom navigation bar with optimized rendering across Android 7–15+, including compatibility fallback for older phones, low-RAM devices, and battery-saver modes.
- **Dedicated Anime &amp; Discovery Feeds** — Browse AniList-powered anime alongside **Because You Watched** recommendations, an **Airing Calendar**, and regional/language hubs (including Hindi and Anime).
- **Skip Intro &amp; Recap** — Automatic AniSkip and IntroDB segment lookup with title-based IMDb fallback.
- **External Subtitles &amp; Sync Offset** — Auto-fetch external subtitles with fine-grained SRT/WebVTT timestamp shifting directly inside the player.
- **Instant Next-Episode Preloading** — Prefetches the upcoming episode in the background for seamless binge transitions.
- **Source Health &amp; Auto-Recovery** — Live speed, resolution, and reliability badges per source, paired with `StreamRecoveryPolicy` to exclude dead links and automatically fetch fresh working streams.
- **Full-Source Auto-Fetch &amp; Smart Audio Matching** — Queries all active installed extensions, scrapers, and Stremio addons, while auto-matching default audio languages against regional device preferences.
- **New Episode &amp; Show Alerts** — Background notifications for airing watchlist/continue-watching episodes and recommended shows, with automatic Android 13+ permission prompts.
- **Safer App Updates (`versionCode 2010`)** — Incremented build code and semantic version comparison in `AppUpdateChecker` so older GitHub releases are never offered as downgrades.

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=rect&color=0:0d1117,50:3ddc84,100:0d1117&height=2&animation=twinkling" width="85%" alt="Animated Divider" />
</p>

## Core Features

- **Dark, AMOLED &amp; Light Themes** — Switch effortlessly between Dark Mode, AMOLED Pure Black, and Light Mode from Settings or the navigation drawer.
- **Multi-Profile System &amp; Setup Wizard** — "Who's Watching" profiles with avatars, optional PIN protection, per-profile audio/quality preferences, and guided first-launch onboarding.
- **Dynamic Edge-to-Edge Material 3 UI** — Built with Jetpack Compose, adaptive ambient artwork palettes, frosted glass chrome, and responsive animations.
- **Extensions, Scrapers &amp; Stremio Addons** — Switch sources from the **Choose source** drawer and manage provider extensions, scraper plugins, and Stremio addons from the Provider Manager.
- **Native Playback Engine** — AndroidX Media3 (ExoPlayer) with FFmpeg software audio/video decoding, HLS &amp; DASH streaming, shader-based video upscaling, customizable subtitles, aspect ratios, playback speed, brightness/volume gestures, and Picture-in-Picture mode.
- **Torrent &amp; Debrid Streaming** — Built-in `libtorrent4j` streaming server plus Real-Debrid, AllDebrid, and TorBox support.
- **Cloud Sync &amp; External Trackers** — Firebase Auth (Google Sign-In via Credential Manager), Firestore watchlist and resume sync, plus Trakt and Simkl integration.
- **Google Cast Integration** — Stream to Cast-enabled TVs and speakers with a mini cast bar, expanded controller, and local LAN relay.
- **Watchlist, Continue Watching &amp; Downloads** — Smart resume (movies resume directly; series open episode details), cross-provider bookmarking, batch episode downloads, HLS downloads, and offline library playback.

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=rect&color=0:0d1117,50:3ddc84,100:0d1117&height=2&animation=twinkling" width="85%" alt="Animated Divider" />
</p>

## App Information

| Property | Value |
| :--- | :--- |
| **App Name** | MOME |
| **Package Name** | `com.tpxstudio.mome` |
| **Version Name** | `1.0.4` |
| **Version Code** | `2010` |
| **Min SDK** | Android 7.0 (API 24) |
| **Target / Compile SDK** | Android 15 (API 35) |
| **Language &amp; UI** | Kotlin, Jetpack Compose, Material 3 |

---

## Tech Stack

- **UI &amp; Graphics**: Jetpack Compose, Material 3, Coil (`coil-compose`)
- **Media &amp; Streaming**: AndroidX Media3 (ExoPlayer, HLS, DASH, MediaSession, UI), Jellyfin Media3 FFmpeg Decoder, NanoHTTPD, libtorrent4j
- **Casting**: Google Cast Framework (`play-services-cast-framework`), AndroidX MediaRouter
- **Cloud &amp; Identity**: Firebase Auth, Cloud Firestore, Analytics, Remote Config, Jetpack Credential Manager (Google Sign-In)
- **Integrations &amp; Metadata**: TMDB, AniList, Trakt, Simkl, AniSkip / IntroDB, Stremio Addons
- **Networking &amp; Background**: OkHttp, Kotlin Coroutines &amp; Flow, AndroidX WorkManager

---

## Building from Source

### Prerequisites
- JDK 17
- Android SDK (API 35)
- Gradle 8.x (or Android Studio Ladybug+)

### Build Debug APK
```bash
git clone <your-repository-url>
cd mome
./gradlew assembleDebug
```

The generated APK will be located at:
```text
app/build/outputs/apk/debug/app-debug.apk
```

---

## Project Structure

```text
.
├── app/
│   ├── build.gradle.kts
│   └── src/main/
│       ├── AndroidManifest.xml
│       ├── assets/
│       ├── java/com/tpxstudio/mome/
│       │   ├── backend/        # Provider runtime, Live TV, trackers, torrent & downloads
│       │   └── ui/             # Compose screens, theme, player, cast & components
│       └── res/                # Drawables, adaptive launcher icon, typography & strings
├── screenshots/                # App UI screenshots referenced in README.md
├── CHANGELOG.md                # Release history and feature changelog
├── LICENSE                     # MIT License
└── README.md
```

---

## License

This project is open source and licensed under the **MIT License**. Anyone is free to copy, use, modify, merge, publish, distribute, sublicense, and/or sell copies of this code.

See the [LICENSE](LICENSE) file for the full license text.

<!-- Animated Footer Wave -->
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:3ddc84,45:112a20,100:0d1117&height=95&section=footer&animation=fadeIn" width="100%" alt="MOME Footer Wave" />
</p>

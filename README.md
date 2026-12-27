# RTR Link website

Static pages for [RTR Link](https://github.com/unbolted-in/rtr310-ble-companion), published with GitHub Pages from `main`. Plain HTML and CSS, no build step.

| File | Page |
|---|---|
| `index.html` | Features, comparison, download |
| `android-install.html` | Install the APK |
| `ios-install.html` | Install with Xcode |
| `google-api-key.html` | Google key for iPhone navigation |
| `elm327.html` | Engine data adapter |

## Preview

```sh
python3 -m http.server 8000
```

Open <http://localhost:8000>.

## Release a new Android version

1. In the app repository raise `versionCode` and `versionName` in `android/app/build.gradle`.
2. Build a signed release APK in Android Studio, with the same key as before.
3. Copy it to `downloads/rtr-link-android-<version>.apk`.
4. Change the version and the link in `index.html` and `android-install.html`.

## Pictures

- The phone screens are HTML and CSS drawings of the app with sample values, not screenshots.
- `app-bike.webp` and `apache-rtr-310-official.webp` are TVS product images. See [CREDITS.md](CREDITS.md).

Don't use pictures that show an API key, chassis number, phone number or location.

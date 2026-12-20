# Qupa — agent guide

Party quiz for Google TV and Android TV. The TV runs a local web server; phones join by QR code and buzz in. Open source (MIT), on Google Play.

Read first: `README.md` (Develop section), `CONTRIBUTING.md`, `docs/ROADMAP.md`.

## Check your work

```
./check.sh          # :core:test, :app:testDebugUnitTest, :app:lintDebug, :app:assembleDebug
./check.sh usage    # prints telemetry=none
```

Needs JDK 17 or newer and the Android SDK (`local.properties`, gitignored). Run `./check.sh` before you push.
`git config core.hooksPath .githooks` once per clone turns on the repo's commit and push hooks.

## Layout

- `core/` — pure Kotlin, no Android: game engine, wire protocol, question bank, Ktor server, sound synthesizer. JVM tests.
- `app/` — Android TV app: Compose for TV screens, DataStore, QR code, sound.
- `app/src/main/assets/web/index.html` — the phone page. One self-contained file, no CDN.
- `app/src/main/assets/questions/en.json` — the question bank.
- `docs/` — project page, `ROADMAP.md`, `privacy.md`, `PLAY-STORE.md`, `play/` (store listing and screenshots).
- `tools/` — `fetch-opentdb.py`, `make-banner.swift`, `play-listing.sh`.
- `./gradlew :core:devServer` serves the phone page on your laptop with bot players.

## Conventions

- Keep game rules in `core/` with a JVM test. The app only draws state.
- The app has no analytics, no ads, no accounts and no outgoing network calls. Do not add any.
- Everything committed is in English. Exception: `app/src/main/res/values-es`, `values-ru` and `docs/play/listing/<lang>/` stay in their language. Never translate them.
- Add a new UI string to `values`, `values-es` and `values-ru` together.

## Do not touch

- `docs/readme/*.svg` — drawn from `docs/readme/spec.json`. Edit the spec, not the SVGs.
- `.github/made-by.svg`, `.github/egg/xmas.svg` and the `Made by` footer in `README.md`.
- `.githooks/` — written by a tool. Never bypass hooks with `--no-verify`.
- `app/src/main/assets/questions/en.json` — rebuilt by `tools/fetch-opentdb.py`. Do not edit by hand.
- Signing files, `*.jks`, `*.keystore`, `local.properties`. Never commit a key or a secret.
- `docs/PLAY-STORE.md` and `docs/play/` are the store answers. Change them only with the feature they describe.

## Pull requests

Open a pull request; the owner merges. One logical change per PR. Merge commits, never squash. Never force-push.

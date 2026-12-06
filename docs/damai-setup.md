# Setting Up DaMai Voice on a New Mac

DaMai Voice (大麥語音, bundle ID `io.github.zbryikt.inputmethod.DaMaiVoice`) is
built from the `damai` branch and installed from source on each Mac. These are
the steps for a coding agent (or a person) to follow on a fresh machine.

## 1. Prerequisites

- Xcode is installed, and its first launch setup has run:
  ```bash
  sudo xcodebuild -runFirstLaunch
  ```
- The repository is cloned on the `damai` branch:
  ```bash
  git clone -b damai https://github.com/zbryikt/McBopomofo.git
  ```

## 2. First Install

A new bundle ID has to be registered by the installer app before the input
method shows up in the input menu. Build and run the installer once:

```bash
xcodebuild -project McBopomofo.xcodeproj -scheme McBopomofoInstaller -configuration Debug build
open "$(xcodebuild -project McBopomofo.xcodeproj -scheme McBopomofoInstaller -configuration Debug \
    -showBuildSettings 2>/dev/null | awk -F ' = ' '/^ *BUILT_PRODUCTS_DIR /{print $2; exit}')/McBopomofoInstaller.app"
```

Click Install in the installer window. If the input method still does not
appear, log out and log back in.

Optional: if `~/workspace/devsuite/init-codesign.sh` exists on this Mac, run it
first. It makes the "devsuite code signing" identity, which
`Source/Tools/dev-install.sh` uses to sign the bundle so that macOS keeps the
microphone permission across rebuilds. Without it, the script skips signing.

## 3. Updating

After the first install, update with:

```bash
git pull
Source/Tools/dev-install.sh
```

Then switch to another input source and back to load the new build.

## 4. Voice Input Settings (done by the user)

The API keys are secrets. An agent must not ask for them, write them, or print
the key file. The user puts them in place:

1. Create a dotenv-style file with `OPENAI_API_KEY=...` and/or
   `ELEVENLABS_API_KEY=...`. The default location is
   `~/Library/Application Support/DaMaiVoice/voice-input.env`. To use another
   file, point the preference at it:
   ```bash
   defaults write io.github.zbryikt.inputmethod.DaMaiVoice VoiceInputAPIKeyFile "~/path/to/file.env"
   ```
2. Turn voice input on. It is off by default and has no checkbox in the
   preferences window yet:
   ```bash
   defaults write io.github.zbryikt.inputmethod.DaMaiVoice VoiceInputEnabled -bool true
   ```
3. Add DaMai Voice in System Settings > Keyboard > Input Sources, and allow
   microphone access when macOS asks at the first recording.

Leave `VoiceInputDebug` off.

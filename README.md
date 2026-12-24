# Keel for Homebrew

<img src="https://raw.githubusercontent.com/uniqueopensource/Keel/68284005531f112a9b2dedffa42fe09479dd474f/assets/keel-logo.svg" alt="Keel logo" width="112" height="112" />

Official UniqueOSS tap for [Keel](https://github.com/uniqueopensource/Keel).

```sh
brew tap uniqueopensource/keel
brew install uniqueopensource/keel/keel
keel --help
```

Requires Homebrew and Node.js 24.24 or newer in the 24.x line (installed by Homebrew). Tested installation, help, local metadata verification, drift detection and uninstall on Linux x64 and ARM64 and macOS Apple Silicon. Intel macOS has not been qualified through Homebrew; use the [portable CLI or npm package](https://github.com/uniqueopensource/Keel/releases/tag/v0.1.0) there.

- [Release and checksums](https://github.com/uniqueopensource/Keel/releases/tag/v0.1.0)
- [Linux qualification](https://github.com/uniqueopensource/Keel/actions/runs/51512301447)
- [macOS qualification](https://github.com/uniqueopensource/Keel/actions/runs/51513310130)

Keel provides bounded, local metadata inspection; this release is a pre-release, not an audited production system. Apache-2.0.

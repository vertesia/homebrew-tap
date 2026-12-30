# Vertesia Homebrew tap

This tap tracks stable [Tarmon releases](https://github.com/vertesia/tarmon/releases). The first stable release with a signed formula makes the following command available on Apple Silicon, Intel Macs and Linux ARM64 and x86-64.

```sh
brew install vertesia/tap/tarmon
tarmon --version
```

If Homebrew prompts for trust, review the formula and run `brew trust --formula vertesia/tap/tarmon`.

The update workflow checks the latest stable release every six hours and on manual dispatch. It verifies the formula's GitHub attestation against the Tarmon release workflow and tag before committing it. Each platform archive has its own SHA-256 checksum. Prereleases are excluded.

Licensed under [Apache-2.0](LICENSE).

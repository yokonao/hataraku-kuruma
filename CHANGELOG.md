# Changelog

## v0.3.2 - 2026-12-27

### Security

- Built with Go 1.27.5, which includes security fixes to the `encoding/json`, `encoding/json/v2`, `mime`, `mime/multipart`, and `net/http` packages.

## v0.3.1 - 2026-11-29

### Security

- Built with Go 1.27.4. Since v0.3.0 (Go 1.27.2), Go 1.27.3 and 1.27.4 include security fixes to cgo, the `go` command, the compiler, the linker, and the `crypto/x509` and `net/http` packages.

## v0.3.0 - 2026-10-17

### Changed

- Vehicles are drawn about twice as large, close to the size of sl's train.
- Trucks and construction machines puff smoke, and crawler tracks show spinning rollers.

## v0.2.0 - 2026-10-17

### Added

- `--loop` keeps driving vehicles until interrupted. Random vehicles never repeat back to back; with `--kind`, the same vehicle drives again and again.

## v0.1.1 - 2026-10-17

### Fixed

- A vehicle drives in from the right edge. It was drawn from the left edge and stood still until it reached it.

## v0.1.0 - 2026-10-17

Initial release.

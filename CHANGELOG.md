# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project roughly adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## Unreleased

### Added

- Added `pod_parse --bin` support for searching `PATH` before direct file
  lookup.
- Added `PodNode.child_count()` for portable child-count checks.

### Fixed

- Fixed `pod_parse` option handling across runtimes.
- Fixed POD path stringification for `zuzu-js`.
- Skipped nested `zuzu-js` script-runner checks where child arguments are not
  propagated by `Proc.run`.

## 0.0.2 - 2026-05-28

### Added

- Started keeping a changelog. (tobyink)
- Added a LICENCE file. (tobyink)
- Changed status to "stable". (tobyink)

## 0.0.1 - 2026-05-28

*First release.*

# Research: sources/icecream/tests/Makefile.am

## Purpose
This Automake fragment drives the test harness entry points for the Icecream test suite. It defines lenient versus strict modes, prepares required privileges for `iceccd`, and dispatches into shell-based test orchestration.

## Important APIs/Data Structures
- Targets: `test`, `test-strict`, `test-prepare`, `test-full`, and `test-run`.
- Variables: `STRICT`, `VALGRIND`, `SUDO`, `prefix`, `builddir`, and `srcdir`.
- Distributed scripts: `test.sh` and `test-setup.sh` via `check_SCRIPTS` and `EXTRA_DIST`.

## Control Flow
- `test` aliases to `test-full`.
- `test-strict` reruns `test` with `STRICT=1`.
- `test-prepare` warms `sudo` credentials or grants `cap_sys_chroot` to `${sbindir}/iceccd` through `setcap` or `filecap`.
- `test-run` resolves paths and launches `test.sh` with builddir, strictness, valgrind, and sudo parameters.

## Dependencies
- GNU Make and Automake variables.
- External tools: `sudo`, `realpath`, `setcap`, `filecap`, and `/bin/bash`.
- The unlisted `test.sh` and `test-setup.sh` scripts.

## Integration Points
- The small source fixtures in `sources/icecream/tests/` are compiled or executed under this harness.
- Capability setup is tied to `iceccd` behavior, especially chroot-related tests.

## Risks
- Test behavior depends heavily on host privileges and external tools.
- Missing capabilities do not always hard-fail in lenient mode, which can hide skipped coverage.
- The orchestration logic lives mostly outside the listed subset in `test.sh`.

## Test/Build Signals
- This file is itself the primary test entry point in the listed subset.
- `test-strict` is the strongest signal because it fails when tests are skipped.

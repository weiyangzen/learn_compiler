# Research: sources/linux/scripts/pahole-version.sh

## Purpose
`pahole-version.sh` reports the installed `pahole` version in compact numeric form for build checks.

## Important APIs/Data Structures
Usage is `pahole-version.sh pahole-command [args...]`. It executes the provided command with `--version` and transforms `vMAJOR.MINOR` into `MAJORMINOR`.

## Control Flow
If the command is not executable in `PATH`, it prints `0` and exits nonzero. Otherwise it runs `--version` and applies a sed expression.

## Dependencies
It depends on POSIX shell, `command -v`, the pahole executable, and sed.

## Integration Points
Kbuild uses this to gate BTF/debug-info features that require minimum dwarves/pahole versions.

## Risks
Version parsing ignores patch versions and assumes output begins with `v<major>.<minor>`. Nonstandard version strings can pass through malformed.

## Test/Build Signals
Expected output for `v1.19` is `119`; missing command prints `0`.

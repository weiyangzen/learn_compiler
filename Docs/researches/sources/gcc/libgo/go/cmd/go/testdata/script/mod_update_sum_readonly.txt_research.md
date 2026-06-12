# Research: sources/gcc/libgo/go/cmd/go/testdata/script/mod_update_sum_readonly.txt

## Purpose
This script test exercises module checksum maintenance under restricted write modes. When finding the latest version of a module, we should not download version contents. Previously, we downloaded .zip files to determine whether a real .mod file was present in order to decide whether +incompatible versions could be "latest". Verifies #47377. It acts as a regression fixture for `cmd/go`, encoding the command sequence and observable outcomes that should remain stable across future loader, module, workspace, vendor, build, or test-system changes.

## Important APIs/Data Structures
- The dominant command surface is `go list`, `go mod`, `go clean`; these are the `cmd/go` entry points whose behavior this script freezes.
- Key embedded data structures are the inline fixture files `go.mod`, `go.sum`.

## Control Flow
1. When finding the latest version of a module, we should not download version contents. Previously, we downloaded .zip files to determine whether a real .mod file was present in order to decide whether +incompatible versions could be "latest". Verifies #47377.
2. rsc.io/breaker has two versions, neither of which has a .mod file.
3. Delete downloaded .zip files.
4. The run is closed out with `stdout` checks and `!`-prefixed expected failures, so most of the scenario’s value is in user-visible verification rather than setup alone.

## Dependencies
- The file is consumed by the `cmd/go` script test harness, so every line uses the txtar-like command language (`env`, `cd`, `stdout`, `stderr`, `cmpenv`, `grep`, `!` for expected failure, and fixture sections introduced by `-- path --`).
- Primary toolchain surface: `go list`, `go mod`, `go clean`.
- Non-`go` helpers used by the script include `stdout`, `grep`, `exists`, so the test also depends on shell-visible filesystem or process behavior.
- The script embeds 2 fixture file(s): `go.mod`, `go.sum`. That includes 0 Go source file(s), 1 module/workspace file(s), and 1 additional asset or helper file(s).

## Integration Points
- This script anchors the `mod_update_sum_readonly.txt` regression in the `module checksum maintenance under restricted write modes` coverage area of `cmd/go`, so it serves as an executable behavioral contract rather than a reusable program module.
- Embedded `go.mod` or `go.work` fixtures integrate directly with module/workspace loading, letting the script observe version selection, replacement, and metadata rewrite behavior.

## Risks
- Checksum drift can either mask tampering or make otherwise valid builds fail when `go.sum` updates are suppressed or stale

## Test/Build Signals
- The script issues 5 direct `go` command invocation(s), mixing success paths with expected failures to pin both normal behavior and diagnostics.
- Observed outputs are validated with `stdout`, so the test is sensitive to exact text, regex shape, and file-content mutations.
- Inline fixtures make the script self-contained: 2 embedded file(s) are materialized before execution, so outcomes depend on the declared miniature package/module graph instead of ambient repository state.

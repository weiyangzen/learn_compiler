# Research: sources/gcc/libgo/go/cmd/go/testdata/script/test_race_install.txt

## Purpose
This script test exercises race-enabled test/build/install flows. Make sure go test -i -race doesn't rebuild cached packages It acts as a regression fixture for `cmd/go`, encoding the command sequence and observable outcomes that should remain stable across future loader, module, workspace, vendor, build, or test-system changes.

## Important APIs/Data Structures
- The dominant command surface is `go install`, `go test`; these are the `cmd/go` entry points whose behavior this script freezes.
- Key embedded data structures are the inline fixture files `go.mod`, `pkg/pkg.go`, `stderr.txt`.
- Feature guards such as `[!race] skip`, `[short] skip` define when the scenario is expected to run, avoiding false negatives on builders that intentionally lack the required capability.

## Control Flow
1. Make sure go test -i -race doesn't rebuild cached packages

## Dependencies
- The file is consumed by the `cmd/go` script test harness, so every line uses the txtar-like command language (`env`, `cd`, `stdout`, `stderr`, `cmpenv`, `grep`, `!` for expected failure, and fixture sections introduced by `-- path --`).
- Primary toolchain surface: `go install`, `go test`.
- Scenario gating depends on skip/feature guards such as `[!race] skip`, `[short] skip`.
- Non-`go` helpers used by the script include `mkdir`, `cmp`, so the test also depends on shell-visible filesystem or process behavior.
- The script embeds 3 fixture file(s): `go.mod`, `pkg/pkg.go`, `stderr.txt`. That includes 1 Go source file(s), 1 module/workspace file(s), and 1 additional asset or helper file(s).

## Integration Points
- This script anchors the `test_race_install.txt` regression in the `race-enabled test/build/install flows` coverage area of `cmd/go`, so it serves as an executable behavioral contract rather than a reusable program module.
- Embedded `go.mod` or `go.work` fixtures integrate directly with module/workspace loading, letting the script observe version selection, replacement, and metadata rewrite behavior.
- Embedded Go sources provide the package graph, tests, fuzz targets, examples, or main packages that trigger the specific loader/build behavior under scrutiny.
- Because the assertions inspect command output and sometimes built binaries or generated files, the scenario integrates package loading with build, execution, or metadata inspection paths.

## Risks
- Race-mode regressions are easy to miss because they only appear with the special build mode, toolchain flags, or cgo/install paths
- Test-runner regressions often surface as wrong exit codes, reordered output, cache misuse, or mismatches between package build failures and test result summaries

## Test/Build Signals
- Execution is gated by `[!race] skip`, `[short] skip`, which documents the builder features required for the assertions to be valid.
- The script issues 2 direct `go` command invocation(s), mixing success paths with expected failures to pin both normal behavior and diagnostics.
- Inline fixtures make the script self-contained: 3 embedded file(s) are materialized before execution, so outcomes depend on the declared miniature package/module graph instead of ambient repository state.

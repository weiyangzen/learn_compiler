# Research: sources/gcc/libgo/go/cmd/go/testdata/script/vet.txt

## Purpose
This script test exercises `go vet` package loading, dependency traversal, and flag handling. Package with external tests It acts as a regression fixture for `cmd/go`, encoding the command sequence and observable outcomes that should remain stable across future loader, module, workspace, vendor, build, or test-system changes.

## Important APIs/Data Structures
- The dominant command surface is `go vet`; these are the `cmd/go` entry points whose behavior this script freezes.
- Key embedded data structures are the inline fixture files `go.mod`, `vetpkg/a_test.go`, `vetpkg/b.go`, `vetpkg/c.go`, `onlytest/p_test.go`, `onlycgo/p.go`.
- Feature guards such as `[!cgo] skip`, `[short] skip` define when the scenario is expected to run, avoiding false negatives on builders that intentionally lack the required capability.

## Control Flow
1. Package with external tests
2. With only test files (tests issue #23395)
3. With only cgo files (tests issue #24193)
4. The run is closed out with `stderr` checks and `!`-prefixed expected failures, so most of the scenario’s value is in user-visible verification rather than setup alone.

## Dependencies
- The file is consumed by the `cmd/go` script test harness, so every line uses the txtar-like command language (`env`, `cd`, `stdout`, `stderr`, `cmpenv`, `grep`, `!` for expected failure, and fixture sections introduced by `-- path --`).
- Primary toolchain surface: `go vet`.
- Scenario gating depends on skip/feature guards such as `[!cgo] skip`, `[short] skip`.
- Non-`go` helpers used by the script include `stderr`, so the test also depends on shell-visible filesystem or process behavior.
- The script embeds 6 fixture file(s): `go.mod`, `vetpkg/a_test.go`, `vetpkg/b.go`, `vetpkg/c.go`, `onlytest/p_test.go`, `onlycgo/p.go`. That includes 5 Go source file(s), 1 module/workspace file(s), and 0 additional asset or helper file(s).

## Integration Points
- This script anchors the `vet.txt` regression in the ``go vet` package loading, dependency traversal, and flag handling` coverage area of `cmd/go`, so it serves as an executable behavioral contract rather than a reusable program module.
- Embedded `go.mod` or `go.work` fixtures integrate directly with module/workspace loading, letting the script observe version selection, replacement, and metadata rewrite behavior.
- Embedded Go sources provide the package graph, tests, fuzz targets, examples, or main packages that trigger the specific loader/build behavior under scrutiny.
- Because the assertions inspect command output and sometimes built binaries or generated files, the scenario integrates package loading with build, execution, or metadata inspection paths.

## Risks
- Vet integration failures can misreport diagnostics, skip packages, or break flag plumbing between `go test` and `go vet`

## Test/Build Signals
- Execution is gated by `[!cgo] skip`, `[short] skip`, which documents the builder features required for the assertions to be valid.
- The script issues 6 direct `go` command invocation(s), mixing success paths with expected failures to pin both normal behavior and diagnostics.
- Observed outputs are validated with `stderr`, so the test is sensitive to exact text, regex shape, and file-content mutations.
- Inline fixtures make the script self-contained: 6 embedded file(s) are materialized before execution, so outcomes depend on the declared miniature package/module graph instead of ambient repository state.

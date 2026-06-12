# Research: sources/gcc/libgo/go/cmd/go/testdata/script/test_fuzz_test_race.txt

## Purpose
This script test exercises fuzzing execution, corpus handling, caching, minimization, and failure semantics in `go test`. Test that when both race detection and coverage instrumentation are enabled, and seed values are being executed, the race detector isn't mistakenly triggered. It acts as a regression fixture for `cmd/go`, encoding the command sequence and observable outcomes that should remain stable across future loader, module, workspace, vendor, build, or test-system changes.

## Important APIs/Data Structures
- The dominant command surface is `go test`; these are the `cmd/go` entry points whose behavior this script freezes.
- Key embedded data structures are the inline fixture files `go.mod`, `race_test.go`.
- Feature guards such as `[short] skip`, `[!fuzz] skip`, `[!race] skip` define when the scenario is expected to run, avoiding false negatives on builders that intentionally lack the required capability.

## Control Flow
1. Test that when both race detection and coverage instrumentation are enabled, and seed values are being executed, the race detector isn't mistakenly triggered.
2. Test with coverage instrumentation enabled (-fuzz) and race instrumentation but without actually fuzzing the target (by using a non-matching pattern)
3. Test with just race instrumentation enabled

## Dependencies
- The file is consumed by the `cmd/go` script test harness, so every line uses the txtar-like command language (`env`, `cd`, `stdout`, `stderr`, `cmpenv`, `grep`, `!` for expected failure, and fixture sections introduced by `-- path --`).
- Primary toolchain surface: `go test`.
- Scenario gating depends on skip/feature guards such as `[short] skip`, `[!fuzz] skip`, `[!race] skip`.
- Non-`go` helpers used by the script include `stderr`, so the test also depends on shell-visible filesystem or process behavior.
- The script embeds 2 fixture file(s): `go.mod`, `race_test.go`. That includes 1 Go source file(s), 1 module/workspace file(s), and 0 additional asset or helper file(s).

## Integration Points
- This script anchors the `test_fuzz_test_race.txt` regression in the `fuzzing execution, corpus handling, caching, minimization, and failure semantics in `go test`` coverage area of `cmd/go`, so it serves as an executable behavioral contract rather than a reusable program module.
- Embedded `go.mod` or `go.work` fixtures integrate directly with module/workspace loading, letting the script observe version selection, replacement, and metadata rewrite behavior.
- Embedded Go sources provide the package graph, tests, fuzz targets, examples, or main packages that trigger the specific loader/build behavior under scrutiny.
- Because the assertions inspect command output and sometimes built binaries or generated files, the scenario integrates package loading with build, execution, or metadata inspection paths.

## Risks
- Fuzzing regressions often surface as incorrect exit codes, corpus decoding mistakes, cache poisoning, or missed minimization/cleanup behavior
- Race-mode regressions are easy to miss because they only appear with the special build mode, toolchain flags, or cgo/install paths

## Test/Build Signals
- Execution is gated by `[short] skip`, `[!fuzz] skip`, `[!race] skip`, which documents the builder features required for the assertions to be valid.
- The script issues 3 direct `go` command invocation(s), mixing success paths with expected failures to pin both normal behavior and diagnostics.
- Inline fixtures make the script self-contained: 2 embedded file(s) are materialized before execution, so outcomes depend on the declared miniature package/module graph instead of ambient repository state.

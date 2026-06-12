# Research: sources/gcc/libgo/go/cmd/go/testdata/script/test_fuzz.txt

## Purpose
This script test exercises fuzzing execution, corpus handling, caching, minimization, and failure semantics in `go test`. Test that running a fuzz target that returns without failing or calling f.Fuzz fails and causes a non-zero exit status. It acts as a regression fixture for `cmd/go`, encoding the command sequence and observable outcomes that should remain stable across future loader, module, workspace, vendor, build, or test-system changes.

## Important APIs/Data Structures
- The dominant command surface is `go test`; these are the `cmd/go` entry points whose behavior this script freezes.
- Key embedded data structures are the inline fixture files `noop_fuzz_test.go`, `error_fuzz_test.go`, `fatal_fuzz_test.go`, `panic_fuzz_test.go`, `success_fuzz_test.go`, `skipped_fuzz_test.go`, `fatal_fuzz_fn_fuzz_test.go`, `error_fuzz_fn_fuzz_test.go`, with additional fixtures extending the scenario.
- Feature guards such as `[!fuzz] skip`, `[short] stop` define when the scenario is expected to run, avoiding false negatives on builders that intentionally lack the required capability.

## Control Flow
1. Test that running a fuzz target that returns without failing or calling f.Fuzz fails and causes a non-zero exit status.
2. Test that fuzzing a fuzz target that returns without failing or calling f.Fuzz fails and causes a non-zero exit status.
3. Test that calling f.Error in a fuzz target causes a non-zero exit status.
4. The run is closed out with `stdout` checks and `!`-prefixed expected failures, so most of the scenario’s value is in user-visible verification rather than setup alone.

## Dependencies
- The file is consumed by the `cmd/go` script test harness, so every line uses the txtar-like command language (`env`, `cd`, `stdout`, `stderr`, `cmpenv`, `grep`, `!` for expected failure, and fixture sections introduced by `-- path --`).
- Primary toolchain surface: `go test`.
- Scenario gating depends on skip/feature guards such as `[!fuzz] skip`, `[short] stop`.
- Non-`go` helpers used by the script include `stdout`, so the test also depends on shell-visible filesystem or process behavior.
- The script embeds 23 fixture file(s): `noop_fuzz_test.go`, `error_fuzz_test.go`, `fatal_fuzz_test.go`, `panic_fuzz_test.go`, `success_fuzz_test.go`, `skipped_fuzz_test.go`, plus 17 more fixture file(s). That includes 17 Go source file(s), 0 module/workspace file(s), and 6 additional asset or helper file(s).

## Integration Points
- This script anchors the `test_fuzz.txt` regression in the `fuzzing execution, corpus handling, caching, minimization, and failure semantics in `go test`` coverage area of `cmd/go`, so it serves as an executable behavioral contract rather than a reusable program module.
- Embedded Go sources provide the package graph, tests, fuzz targets, examples, or main packages that trigger the specific loader/build behavior under scrutiny.
- Because the assertions inspect command output and sometimes built binaries or generated files, the scenario integrates package loading with build, execution, or metadata inspection paths.

## Risks
- Fuzzing regressions often surface as incorrect exit codes, corpus decoding mistakes, cache poisoning, or missed minimization/cleanup behavior

## Test/Build Signals
- Execution is gated by `[!fuzz] skip`, `[short] stop`, which documents the builder features required for the assertions to be valid.
- The script issues 35 direct `go` command invocation(s), mixing success paths with expected failures to pin both normal behavior and diagnostics.
- Observed outputs are validated with `stdout`, so the test is sensitive to exact text, regex shape, and file-content mutations.
- Inline fixtures make the script self-contained: 23 embedded file(s) are materialized before execution, so outcomes depend on the declared miniature package/module graph instead of ambient repository state.

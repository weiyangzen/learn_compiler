# Research: sources/gcc/libgo/go/cmd/go/testdata/script/test_fuzz_io_error.txt

## Purpose
This script test exercises fuzzing execution, corpus handling, caching, minimization, and failure semantics in `go test`. Test that when the coordinator experiences an I/O error communicating with a worker, the coordinator stops the worker and reports the error. The coordinator should not record a crasher. We simulate an I/O error in the test by writing garbage to fuzz_out. This is unlikely, but possible. It's difficult to simulate interruptions due to ^C and EOF errors which are more common. We don't report those. It acts as a regression fixture for `cmd/go`, encoding the command sequence and observable outcomes that should remain stable across future loader, module, workspace, vendor, build, or test-system changes.

## Important APIs/Data Structures
- The dominant command surface is `go test`; these are the `cmd/go` entry points whose behavior this script freezes.
- Key embedded data structures are the inline fixture files `go.mod`, `io_error_test.go`, `io_error_windows_test.go`, `io_error_notwindows_test.go`.
- Feature guards such as `[short] skip`, `[!fuzz] skip` define when the scenario is expected to run, avoiding false negatives on builders that intentionally lack the required capability.

## Control Flow
1. Test that when the coordinator experiences an I/O error communicating with a worker, the coordinator stops the worker and reports the error. The coordinator should not record a crasher. We simulate an I/O error in the test by writing garbage to fuzz_out. This is unlikely, but possible. It's difficult to simulate interruptions due to ^C and EOF errors which are more common. We don't report those.
2. If the I/O error occurs before F.Fuzz is called, the coordinator should stop the worker and say that.
3. If the I/O error occurs after F.Fuzz is called (unlikely), just exit. It's hard to distinguish this case from the worker being interrupted by ^C or exiting with status 0 (which it should do when interrupted by ^C).
4. The run is closed out with `stdout` checks and `!`-prefixed expected failures, so most of the scenario’s value is in user-visible verification rather than setup alone.

## Dependencies
- The file is consumed by the `cmd/go` script test harness, so every line uses the txtar-like command language (`env`, `cd`, `stdout`, `stderr`, `cmpenv`, `grep`, `!` for expected failure, and fixture sections introduced by `-- path --`).
- Primary toolchain surface: `go test`.
- Scenario gating depends on skip/feature guards such as `[short] skip`, `[!fuzz] skip`.
- Non-`go` helpers used by the script include `stdout`, `exists`, so the test also depends on shell-visible filesystem or process behavior.
- The script embeds 4 fixture file(s): `go.mod`, `io_error_test.go`, `io_error_windows_test.go`, `io_error_notwindows_test.go`. That includes 3 Go source file(s), 1 module/workspace file(s), and 0 additional asset or helper file(s).

## Integration Points
- This script anchors the `test_fuzz_io_error.txt` regression in the `fuzzing execution, corpus handling, caching, minimization, and failure semantics in `go test`` coverage area of `cmd/go`, so it serves as an executable behavioral contract rather than a reusable program module.
- Embedded `go.mod` or `go.work` fixtures integrate directly with module/workspace loading, letting the script observe version selection, replacement, and metadata rewrite behavior.
- Embedded Go sources provide the package graph, tests, fuzz targets, examples, or main packages that trigger the specific loader/build behavior under scrutiny.
- Because the assertions inspect command output and sometimes built binaries or generated files, the scenario integrates package loading with build, execution, or metadata inspection paths.

## Risks
- Fuzzing regressions often surface as incorrect exit codes, corpus decoding mistakes, cache poisoning, or missed minimization/cleanup behavior

## Test/Build Signals
- Execution is gated by `[short] skip`, `[!fuzz] skip`, which documents the builder features required for the assertions to be valid.
- The script issues 2 direct `go` command invocation(s), mixing success paths with expected failures to pin both normal behavior and diagnostics.
- Observed outputs are validated with `stdout`, so the test is sensitive to exact text, regex shape, and file-content mutations.
- Inline fixtures make the script self-contained: 4 embedded file(s) are materialized before execution, so outcomes depend on the declared miniature package/module graph instead of ambient repository state.

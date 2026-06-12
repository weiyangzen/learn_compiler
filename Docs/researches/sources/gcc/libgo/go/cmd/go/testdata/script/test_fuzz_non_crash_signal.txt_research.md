# Research: sources/gcc/libgo/go/cmd/go/testdata/script/test_fuzz_non_crash_signal.txt

## Purpose
This script test exercises fuzzing execution, corpus handling, caching, minimization, and failure semantics in `go test`. NOTE: this test is skipped on Windows, since there's no concept of signals. When a process terminates another process, it provides an exit code. It acts as a regression fixture for `cmd/go`, encoding the command sequence and observable outcomes that should remain stable across future loader, module, workspace, vendor, build, or test-system changes.

## Important APIs/Data Structures
- The dominant command surface is `go test`; these are the `cmd/go` entry points whose behavior this script freezes.
- Key embedded data structures are the inline fixture files `go.mod`, `fuzz_posix_test.go`.
- Feature guards such as `[windows] skip`, `[!fuzz] skip`, `[short] skip` define when the scenario is expected to run, avoiding false negatives on builders that intentionally lack the required capability.

## Control Flow
1. NOTE: this test is skipped on Windows, since there's no concept of signals. When a process terminates another process, it provides an exit code.
2. FuzzNonCrash sends itself a signal that does not appear to be a crash. We should not save a crasher.
3. FuzzKill sends itself a signal that cannot be caught by the worker process and does not appear to be a crash. We should not save a crasher.
4. The run is closed out with `stdout` checks and `!`-prefixed expected failures, so most of the scenario’s value is in user-visible verification rather than setup alone.

## Dependencies
- The file is consumed by the `cmd/go` script test harness, so every line uses the txtar-like command language (`env`, `cd`, `stdout`, `stderr`, `cmpenv`, `grep`, `!` for expected failure, and fixture sections introduced by `-- path --`).
- Primary toolchain surface: `go test`.
- Scenario gating depends on skip/feature guards such as `[windows] skip`, `[!fuzz] skip`, `[short] skip`.
- Non-`go` helpers used by the script include `exists`, `stdout`, `stderr`, so the test also depends on shell-visible filesystem or process behavior.
- The script embeds 2 fixture file(s): `go.mod`, `fuzz_posix_test.go`. That includes 1 Go source file(s), 1 module/workspace file(s), and 0 additional asset or helper file(s).

## Integration Points
- This script anchors the `test_fuzz_non_crash_signal.txt` regression in the `fuzzing execution, corpus handling, caching, minimization, and failure semantics in `go test`` coverage area of `cmd/go`, so it serves as an executable behavioral contract rather than a reusable program module.
- Embedded `go.mod` or `go.work` fixtures integrate directly with module/workspace loading, letting the script observe version selection, replacement, and metadata rewrite behavior.
- Embedded Go sources provide the package graph, tests, fuzz targets, examples, or main packages that trigger the specific loader/build behavior under scrutiny.
- Because the assertions inspect command output and sometimes built binaries or generated files, the scenario integrates package loading with build, execution, or metadata inspection paths.

## Risks
- Fuzzing regressions often surface as incorrect exit codes, corpus decoding mistakes, cache poisoning, or missed minimization/cleanup behavior

## Test/Build Signals
- Execution is gated by `[windows] skip`, `[!fuzz] skip`, `[short] skip`, which documents the builder features required for the assertions to be valid.
- The script issues 3 direct `go` command invocation(s), mixing success paths with expected failures to pin both normal behavior and diagnostics.
- Observed outputs are validated with `stdout`, so the test is sensitive to exact text, regex shape, and file-content mutations.
- Inline fixtures make the script self-contained: 2 embedded file(s) are materialized before execution, so outcomes depend on the declared miniature package/module graph instead of ambient repository state.

# Research: sources/gcc/libgo/go/cmd/go/testdata/script/test_cleanup_failnow.txt

## Purpose
This script test exercises `go test` execution, filtering, caching, build failure, and reporting semantics. This test could fail if the testing package does not wait until a panicking test does the panic. Turn off multithreading, GC, and async preemption to increase the probability of such a failure. It acts as a regression fixture for `cmd/go`, encoding the command sequence and observable outcomes that should remain stable across future loader, module, workspace, vendor, build, or test-system changes.

## Important APIs/Data Structures
- The dominant command surface is `go test`; these are the `cmd/go` entry points whose behavior this script freezes.
- Important state is pushed through environment variables: `GOMAXPROCS`, `GOGC`, `GODEBUG`. Those knobs select module mode, workspace state, feature flags, or output locations.
- Key embedded data structures are the inline fixture files `cleanup_failnow/panic_nocleanup_test.go`, `cleanup_failnow/panic_withcleanup_test.go`.
- Feature guards such as `[short] skip` define when the scenario is expected to run, avoiding false negatives on builders that intentionally lack the required capability.

## Control Flow
1. This test could fail if the testing package does not wait until a panicking test does the panic. Turn off multithreading, GC, and async preemption to increase the probability of such a failure.
2. If the test exits with 'no tests to run', it means the testing package implementation is incorrect and does not wait until a test panic. If the test exits with '(?s)panic: die.*panic: die', it means the testing package did an extra panic for a panicking test.
3. The run is closed out with `stdout` checks and `!`-prefixed expected failures, so most of the scenario’s value is in user-visible verification rather than setup alone.

## Dependencies
- The file is consumed by the `cmd/go` script test harness, so every line uses the txtar-like command language (`env`, `cd`, `stdout`, `stderr`, `cmpenv`, `grep`, `!` for expected failure, and fixture sections introduced by `-- path --`).
- Primary toolchain surface: `go test`.
- Scenario gating depends on environment knobs such as `GOMAXPROCS`, `GOGC`, `GODEBUG` and skip/feature guards such as `[short] skip`.
- Non-`go` helpers used by the script include `env`, `stdout`, so the test also depends on shell-visible filesystem or process behavior.
- The script embeds 2 fixture file(s): `cleanup_failnow/panic_nocleanup_test.go`, `cleanup_failnow/panic_withcleanup_test.go`. That includes 2 Go source file(s), 0 module/workspace file(s), and 0 additional asset or helper file(s).

## Integration Points
- This script anchors the `test_cleanup_failnow.txt` regression in the ``go test` execution, filtering, caching, build failure, and reporting semantics` coverage area of `cmd/go`, so it serves as an executable behavioral contract rather than a reusable program module.
- Embedded Go sources provide the package graph, tests, fuzz targets, examples, or main packages that trigger the specific loader/build behavior under scrutiny.
- Because the assertions inspect command output and sometimes built binaries or generated files, the scenario integrates package loading with build, execution, or metadata inspection paths.

## Risks
- Test-runner regressions often surface as wrong exit codes, reordered output, cache misuse, or mismatches between package build failures and test result summaries

## Test/Build Signals
- Execution is gated by `[short] skip`, which documents the builder features required for the assertions to be valid.
- The script issues 2 direct `go` command invocation(s), mixing success paths with expected failures to pin both normal behavior and diagnostics.
- Observed outputs are validated with `stdout`, so the test is sensitive to exact text, regex shape, and file-content mutations.
- Inline fixtures make the script self-contained: 2 embedded file(s) are materialized before execution, so outcomes depend on the declared miniature package/module graph instead of ambient repository state.

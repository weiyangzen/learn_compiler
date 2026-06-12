# Research: sources/gcc/libgo/go/cmd/go/testdata/script/test_fuzz_cache.txt

## Purpose
This script test exercises fuzzing execution, corpus handling, caching, minimization, and failure semantics in `go test`. Fuzz cache should not exist after a regular test run. It acts as a regression fixture for `cmd/go`, encoding the command sequence and observable outcomes that should remain stable across future loader, module, workspace, vendor, build, or test-system changes.

## Important APIs/Data Structures
- The dominant command surface is `go test`, `go run`, `go clean`, `go list`, `go install`; these are the `cmd/go` entry points whose behavior this script freezes.
- Important state is pushed through environment variables: `GOCACHE`. Those knobs select module mode, workspace state, feature flags, or output locations.
- Key embedded data structures are the inline fixture files `go.mod`, `y_test.go`, `y.go`, `empty/empty.go`, `contains_files/contains_files.go`.
- Feature guards such as `[!fuzz-instrumented] skip`, `[short] skip` define when the scenario is expected to run, avoiding false negatives on builders that intentionally lack the required capability.

## Control Flow
1. Fuzz cache should not exist after a regular test run.
2. Fuzzing should write interesting values to the cache.
3. 'go clean -cache' should not delete the fuzz cache.
4. The run is closed out with `stdout` checks and `!`-prefixed expected failures, so most of the scenario’s value is in user-visible verification rather than setup alone.

## Dependencies
- The file is consumed by the `cmd/go` script test harness, so every line uses the txtar-like command language (`env`, `cd`, `stdout`, `stderr`, `cmpenv`, `grep`, `!` for expected failure, and fixture sections introduced by `-- path --`).
- Primary toolchain surface: `go test`, `go run`, `go clean`, `go list`, `go install`.
- Scenario gating depends on environment knobs such as `GOCACHE` and skip/feature guards such as `[!fuzz-instrumented] skip`, `[short] skip`.
- Non-`go` helpers used by the script include `env`, `exists`, `stdout`, so the test also depends on shell-visible filesystem or process behavior.
- The script embeds 5 fixture file(s): `go.mod`, `y_test.go`, `y.go`, `empty/empty.go`, `contains_files/contains_files.go`. That includes 4 Go source file(s), 1 module/workspace file(s), and 0 additional asset or helper file(s).

## Integration Points
- This script anchors the `test_fuzz_cache.txt` regression in the `fuzzing execution, corpus handling, caching, minimization, and failure semantics in `go test`` coverage area of `cmd/go`, so it serves as an executable behavioral contract rather than a reusable program module.
- Embedded `go.mod` or `go.work` fixtures integrate directly with module/workspace loading, letting the script observe version selection, replacement, and metadata rewrite behavior.
- Embedded Go sources provide the package graph, tests, fuzz targets, examples, or main packages that trigger the specific loader/build behavior under scrutiny.
- Because the assertions inspect command output and sometimes built binaries or generated files, the scenario integrates package loading with build, execution, or metadata inspection paths.

## Risks
- Fuzzing regressions often surface as incorrect exit codes, corpus decoding mistakes, cache poisoning, or missed minimization/cleanup behavior

## Test/Build Signals
- Execution is gated by `[!fuzz-instrumented] skip`, `[short] skip`, which documents the builder features required for the assertions to be valid.
- The script issues 12 direct `go` command invocation(s), mixing success paths with expected failures to pin both normal behavior and diagnostics.
- Observed outputs are validated with `stdout`, so the test is sensitive to exact text, regex shape, and file-content mutations.
- Inline fixtures make the script self-contained: 5 embedded file(s) are materialized before execution, so outcomes depend on the declared miniature package/module graph instead of ambient repository state.

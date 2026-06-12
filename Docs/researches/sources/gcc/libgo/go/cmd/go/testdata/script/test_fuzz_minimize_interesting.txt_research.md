# Research: sources/gcc/libgo/go/cmd/go/testdata/script/test_fuzz_minimize_interesting.txt

## Purpose
This script test exercises fuzzing execution, corpus handling, caching, minimization, and failure semantics in `go test`. Test that when an interesting value is discovered (one that expands coverage), the fuzzing engine minimizes it before writing it to the cache. The program below starts with a seed value of length 100, but more coverage will be found for any value other than the seed. We should end with a value in the cache of length 1 (the minimizer currently does not produce empty strings). check_cache.go confirms that. We would like to verify that ALL values in the cache were minimized to a length of 1, but this isn't always possible when new coverage is found in functions called by testing or internal/fuzz in the background. It acts as a regression fixture for `cmd/go`, encoding the command sequence and observable outcomes that should remain stable across future loader, module, workspace, vendor, build, or test-system changes.

## Important APIs/Data Structures
- The dominant command surface is `go test`, `go run`; these are the `cmd/go` entry points whose behavior this script freezes.
- Important state is pushed through environment variables: `GOCACHE`. Those knobs select module mode, workspace state, feature flags, or output locations.
- Key embedded data structures are the inline fixture files `go.mod`, `y.go`, `fuzz_test.go`, `check_testdata/check_testdata.go`, `check_cache/check_cache.go`.
- Feature guards such as `[short] skip`, `[!fuzz-instrumented] skip` define when the scenario is expected to run, avoiding false negatives on builders that intentionally lack the required capability.

## Control Flow
1. Test that when an interesting value is discovered (one that expands coverage), the fuzzing engine minimizes it before writing it to the cache. The program below starts with a seed value of length 100, but more coverage will be found for any value other than the seed. We should end with a value in the cache of length 1 (the minimizer currently does not produce empty strings). check_cache.go confirms that. We would like to verify that ALL values in the cache were minimized to a length of 1, but this isn't always possible when new coverage is found in functions called by testing or internal/fuzz in the background.
2. Test that minimization occurs for a crash that appears while minimizing a newly found interesting input. There must be only one worker for this test to be flaky like we want.
3. Check that the input written to testdata will reproduce the error, and is the smallest possible.
4. The run is closed out with `stdout` checks and `!`-prefixed expected failures, so most of the scenario’s value is in user-visible verification rather than setup alone.

## Dependencies
- The file is consumed by the `cmd/go` script test harness, so every line uses the txtar-like command language (`env`, `cd`, `stdout`, `stderr`, `cmpenv`, `grep`, `!` for expected failure, and fixture sections introduced by `-- path --`).
- Primary toolchain surface: `go test`, `go run`.
- Scenario gating depends on environment knobs such as `GOCACHE` and skip/feature guards such as `[short] skip`, `[!fuzz-instrumented] skip`.
- Non-`go` helpers used by the script include `env`, `exec`, `stdout`, so the test also depends on shell-visible filesystem or process behavior.
- The script embeds 5 fixture file(s): `go.mod`, `y.go`, `fuzz_test.go`, `check_testdata/check_testdata.go`, `check_cache/check_cache.go`. That includes 4 Go source file(s), 1 module/workspace file(s), and 0 additional asset or helper file(s).

## Integration Points
- This script anchors the `test_fuzz_minimize_interesting.txt` regression in the `fuzzing execution, corpus handling, caching, minimization, and failure semantics in `go test`` coverage area of `cmd/go`, so it serves as an executable behavioral contract rather than a reusable program module.
- Embedded `go.mod` or `go.work` fixtures integrate directly with module/workspace loading, letting the script observe version selection, replacement, and metadata rewrite behavior.
- Embedded Go sources provide the package graph, tests, fuzz targets, examples, or main packages that trigger the specific loader/build behavior under scrutiny.
- Because the assertions inspect command output and sometimes built binaries or generated files, the scenario integrates package loading with build, execution, or metadata inspection paths.

## Risks
- Fuzzing regressions often surface as incorrect exit codes, corpus decoding mistakes, cache poisoning, or missed minimization/cleanup behavior

## Test/Build Signals
- Execution is gated by `[short] skip`, `[!fuzz-instrumented] skip`, which documents the builder features required for the assertions to be valid.
- The script issues 5 direct `go` command invocation(s), mixing success paths with expected failures to pin both normal behavior and diagnostics.
- Observed outputs are validated with `stdout`, so the test is sensitive to exact text, regex shape, and file-content mutations.
- Inline fixtures make the script self-contained: 5 embedded file(s) are materialized before execution, so outcomes depend on the declared miniature package/module graph instead of ambient repository state.

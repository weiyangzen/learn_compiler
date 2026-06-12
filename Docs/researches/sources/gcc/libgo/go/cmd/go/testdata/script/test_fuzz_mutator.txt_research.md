# Research: sources/gcc/libgo/go/cmd/go/testdata/script/test_fuzz_mutator.txt

## Purpose
This script test exercises fuzzing execution, corpus handling, caching, minimization, and failure semantics in `go test`. Test basic fuzzing mutator behavior. fuzz_test.go has two fuzz targets (FuzzA, FuzzB) which both add a seed value. Each fuzz function writes the input to a log file. The coordinator and worker use separate log files. check_logs.go verifies that the coordinator only tests seed values and the worker tests mutated values on the fuzz target. It acts as a regression fixture for `cmd/go`, encoding the command sequence and observable outcomes that should remain stable across future loader, module, workspace, vendor, build, or test-system changes.

## Important APIs/Data Structures
- The dominant command surface is `go test`, `go run`; these are the `cmd/go` entry points whose behavior this script freezes.
- Key embedded data structures are the inline fixture files `go.mod`, `fuzz_test.go`, `check_logs.go`, `mutator_test.go`.
- Feature guards such as `[!fuzz] skip`, `[short] skip` define when the scenario is expected to run, avoiding false negatives on builders that intentionally lack the required capability.

## Control Flow
1. Test basic fuzzing mutator behavior. fuzz_test.go has two fuzz targets (FuzzA, FuzzB) which both add a seed value. Each fuzz function writes the input to a log file. The coordinator and worker use separate log files. check_logs.go verifies that the coordinator only tests seed values and the worker tests mutated values on the fuzz target.
2. TODO(b/181800488): remove -parallel=1, here and below. For now, when a crash is found, all workers keep running, wasting resources and reducing the number of executions available to the minimizer, increasing flakiness.
3. Test that the mutator is good enough to find several unique mutations.
4. The run is closed out with `stdout` checks and `!`-prefixed expected failures, so most of the scenario’s value is in user-visible verification rather than setup alone.

## Dependencies
- The file is consumed by the `cmd/go` script test harness, so every line uses the txtar-like command language (`env`, `cd`, `stdout`, `stderr`, `cmpenv`, `grep`, `!` for expected failure, and fixture sections introduced by `-- path --`).
- Primary toolchain surface: `go test`, `go run`.
- Scenario gating depends on skip/feature guards such as `[!fuzz] skip`, `[short] skip`.
- Non-`go` helpers used by the script include `stdout`, so the test also depends on shell-visible filesystem or process behavior.
- The script embeds 4 fixture file(s): `go.mod`, `fuzz_test.go`, `check_logs.go`, `mutator_test.go`. That includes 3 Go source file(s), 1 module/workspace file(s), and 0 additional asset or helper file(s).

## Integration Points
- This script anchors the `test_fuzz_mutator.txt` regression in the `fuzzing execution, corpus handling, caching, minimization, and failure semantics in `go test`` coverage area of `cmd/go`, so it serves as an executable behavioral contract rather than a reusable program module.
- Embedded `go.mod` or `go.work` fixtures integrate directly with module/workspace loading, letting the script observe version selection, replacement, and metadata rewrite behavior.
- Embedded Go sources provide the package graph, tests, fuzz targets, examples, or main packages that trigger the specific loader/build behavior under scrutiny.
- Because the assertions inspect command output and sometimes built binaries or generated files, the scenario integrates package loading with build, execution, or metadata inspection paths.

## Risks
- Fuzzing regressions often surface as incorrect exit codes, corpus decoding mistakes, cache poisoning, or missed minimization/cleanup behavior

## Test/Build Signals
- Execution is gated by `[!fuzz] skip`, `[short] skip`, which documents the builder features required for the assertions to be valid.
- The script issues 3 direct `go` command invocation(s), mixing success paths with expected failures to pin both normal behavior and diagnostics.
- Observed outputs are validated with `stdout`, so the test is sensitive to exact text, regex shape, and file-content mutations.
- Inline fixtures make the script self-contained: 4 embedded file(s) are materialized before execution, so outcomes depend on the declared miniature package/module graph instead of ambient repository state.

# Research: sources/gcc/libgo/go/cmd/go/testdata/script/test_xtestonly_works.txt

## Purpose
This script test exercises `go test` execution, filtering, caching, build failure, and reporting semantics. The scenario is driven primarily through `go test xtestonly` and adjacent assertions in the script harness. It acts as a regression fixture for `cmd/go`, encoding the command sequence and observable outcomes that should remain stable across future loader, module, workspace, vendor, build, or test-system changes.

## Important APIs/Data Structures
- The dominant command surface is `go test`; these are the `cmd/go` entry points whose behavior this script freezes.
- Key embedded data structures are the inline fixture files `go.mod`, `f.go`, `f_test.go`.
- Feature guards such as `[short] skip` define when the scenario is expected to run, avoiding false negatives on builders that intentionally lack the required capability.

## Control Flow
1. Configure the scenario and invoke `go test` to drive the main behavior under test.
2. Check user-visible output, file mutations, and expected failures through the script harness assertions.
3. The run is closed out with `stdout` checks and `!`-prefixed expected failures, so most of the scenario’s value is in user-visible verification rather than setup alone.

## Dependencies
- The file is consumed by the `cmd/go` script test harness, so every line uses the txtar-like command language (`env`, `cd`, `stdout`, `stderr`, `cmpenv`, `grep`, `!` for expected failure, and fixture sections introduced by `-- path --`).
- Primary toolchain surface: `go test`.
- Scenario gating depends on skip/feature guards such as `[short] skip`.
- Non-`go` helpers used by the script include `stdout`, so the test also depends on shell-visible filesystem or process behavior.
- The script embeds 3 fixture file(s): `go.mod`, `f.go`, `f_test.go`. That includes 2 Go source file(s), 1 module/workspace file(s), and 0 additional asset or helper file(s).

## Integration Points
- This script anchors the `test_xtestonly_works.txt` regression in the ``go test` execution, filtering, caching, build failure, and reporting semantics` coverage area of `cmd/go`, so it serves as an executable behavioral contract rather than a reusable program module.
- Embedded `go.mod` or `go.work` fixtures integrate directly with module/workspace loading, letting the script observe version selection, replacement, and metadata rewrite behavior.
- Embedded Go sources provide the package graph, tests, fuzz targets, examples, or main packages that trigger the specific loader/build behavior under scrutiny.
- Because the assertions inspect command output and sometimes built binaries or generated files, the scenario integrates package loading with build, execution, or metadata inspection paths.

## Risks
- Workspace resolution depends on relative paths, duplicate detection, and module selection; small ordering bugs can panic or select the wrong main modules
- Test-runner regressions often surface as wrong exit codes, reordered output, cache misuse, or mismatches between package build failures and test result summaries

## Test/Build Signals
- Execution is gated by `[short] skip`, which documents the builder features required for the assertions to be valid.
- The script issues 1 direct `go` command invocation(s), mixing success paths with expected failures to pin both normal behavior and diagnostics.
- Observed outputs are validated with `stdout`, so the test is sensitive to exact text, regex shape, and file-content mutations.
- Inline fixtures make the script self-contained: 3 embedded file(s) are materialized before execution, so outcomes depend on the declared miniature package/module graph instead of ambient repository state.

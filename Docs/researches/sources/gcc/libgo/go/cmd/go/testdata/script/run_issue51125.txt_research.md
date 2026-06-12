# Research: sources/gcc/libgo/go/cmd/go/testdata/script/run_issue51125.txt

## Purpose
This script test exercises `go run` package selection, executable naming, and workspace/vendor/module interactions. Regression test for https://go.dev/issue/51125: Relative import paths (a holdover from GOPATH) were accidentally allowed in module mode. It acts as a regression fixture for `cmd/go`, encoding the command sequence and observable outcomes that should remain stable across future loader, module, workspace, vendor, build, or test-system changes.

## Important APIs/Data Structures
- The dominant command surface is `go run`, `go list`; these are the `cmd/go` entry points whose behavior this script freezes.
- Important state is pushed through environment variables: `GO111MODULE`. Those knobs select module mode, workspace state, feature flags, or output locations.
- Key embedded data structures are the inline fixture files `$WORK/go.mod`, `$WORK/driver.go`, `$WORK/mypkg/code.go`.
- Feature guards such as `[!short] go run driver.go` define when the scenario is expected to run, avoiding false negatives on builders that intentionally lack the required capability.

## Control Flow
1. Regression test for https://go.dev/issue/51125: Relative import paths (a holdover from GOPATH) were accidentally allowed in module mode.
2. Relative imports should not be allowed with a go.mod file.
3. Relative imports should not be allowed in module mode even without a go.mod file.
4. The run is closed out with `stdout`, `stderr` checks and `!`-prefixed expected failures, so most of the scenario’s value is in user-visible verification rather than setup alone.

## Dependencies
- The file is consumed by the `cmd/go` script test harness, so every line uses the txtar-like command language (`env`, `cd`, `stdout`, `stderr`, `cmpenv`, `grep`, `!` for expected failure, and fixture sections introduced by `-- path --`).
- Primary toolchain surface: `go run`, `go list`.
- Scenario gating depends on environment knobs such as `GO111MODULE` and skip/feature guards such as `[!short] go run driver.go`.
- Non-`go` helpers used by the script include `cd`, `stderr`, `stdout`, `rm`, `env`, so the test also depends on shell-visible filesystem or process behavior.
- The script embeds 3 fixture file(s): `$WORK/go.mod`, `$WORK/driver.go`, `$WORK/mypkg/code.go`. That includes 2 Go source file(s), 1 module/workspace file(s), and 0 additional asset or helper file(s).

## Integration Points
- This script anchors the `run_issue51125.txt` regression in the ``go run` package selection, executable naming, and workspace/vendor/module interactions` coverage area of `cmd/go`, so it serves as an executable behavioral contract rather than a reusable program module.
- Embedded `go.mod` or `go.work` fixtures integrate directly with module/workspace loading, letting the script observe version selection, replacement, and metadata rewrite behavior.
- Embedded Go sources provide the package graph, tests, fuzz targets, examples, or main packages that trigger the specific loader/build behavior under scrutiny.
- Because the assertions inspect command output and sometimes built binaries or generated files, the scenario integrates package loading with build, execution, or metadata inspection paths.

## Risks
- `go run` has to reconcile ad-hoc files, packages, and module/workspace state, so path or executable-name regressions show up quickly

## Test/Build Signals
- Execution is gated by `[!short] go run driver.go`, which documents the builder features required for the assertions to be valid.
- The script issues 5 direct `go` command invocation(s), mixing success paths with expected failures to pin both normal behavior and diagnostics.
- Observed outputs are validated with `stdout`, `stderr`, so the test is sensitive to exact text, regex shape, and file-content mutations.
- Inline fixtures make the script self-contained: 3 embedded file(s) are materialized before execution, so outcomes depend on the declared miniature package/module graph instead of ambient repository state.

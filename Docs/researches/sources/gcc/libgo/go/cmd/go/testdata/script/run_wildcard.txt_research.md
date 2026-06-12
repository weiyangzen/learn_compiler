# Research: sources/gcc/libgo/go/cmd/go/testdata/script/run_wildcard.txt

## Purpose
This script test exercises `go run` package selection, executable naming, and workspace/vendor/module interactions. Fix for https://github.com/golang/go/issues/28696: go run x/... should not panic when directory x doesn't exist. It acts as a regression fixture for `cmd/go`, encoding the command sequence and observable outcomes that should remain stable across future loader, module, workspace, vendor, build, or test-system changes.

## Important APIs/Data Structures
- The dominant command surface is `go run`; these are the `cmd/go` entry points whose behavior this script freezes.
- Important state is pushed through environment variables: `GO111MODULE`. Those knobs select module mode, workspace state, feature flags, or output locations.
- This file does not embed fixtures, so the important state lives in script-harness commands, the working directory, and repository-side testdata referenced by the scenario.

## Control Flow
1. Fix for https://github.com/golang/go/issues/28696: go run x/... should not panic when directory x doesn't exist.
2. The run is closed out with `stderr` checks and `!`-prefixed expected failures, so most of the scenario’s value is in user-visible verification rather than setup alone.

## Dependencies
- The file is consumed by the `cmd/go` script test harness, so every line uses the txtar-like command language (`env`, `cd`, `stdout`, `stderr`, `cmpenv`, `grep`, `!` for expected failure, and fixture sections introduced by `-- path --`).
- Primary toolchain surface: `go run`.
- Scenario gating depends on environment knobs such as `GO111MODULE`.
- Non-`go` helpers used by the script include `env`, `stderr`, so the test also depends on shell-visible filesystem or process behavior.

## Integration Points
- This script anchors the `run_wildcard.txt` regression in the ``go run` package selection, executable naming, and workspace/vendor/module interactions` coverage area of `cmd/go`, so it serves as an executable behavioral contract rather than a reusable program module.
- Because the assertions inspect command output and sometimes built binaries or generated files, the scenario integrates package loading with build, execution, or metadata inspection paths.

## Risks
- `go run` has to reconcile ad-hoc files, packages, and module/workspace state, so path or executable-name regressions show up quickly

## Test/Build Signals
- The script issues 1 direct `go` command invocation(s), mixing success paths with expected failures to pin both normal behavior and diagnostics.
- Observed outputs are validated with `stderr`, so the test is sensitive to exact text, regex shape, and file-content mutations.

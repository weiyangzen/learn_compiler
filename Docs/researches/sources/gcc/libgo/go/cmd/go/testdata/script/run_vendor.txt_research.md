# Research: sources/gcc/libgo/go/cmd/go/testdata/script/run_vendor.txt

## Purpose
This script test exercises `go run` package selection, executable naming, and workspace/vendor/module interactions. The scenario is driven primarily through `go run hello.go` and adjacent assertions in the script harness. It acts as a regression fixture for `cmd/go`, encoding the command sequence and observable outcomes that should remain stable across future loader, module, workspace, vendor, build, or test-system changes.

## Important APIs/Data Structures
- The dominant command surface is `go run`; these are the `cmd/go` entry points whose behavior this script freezes.
- Important state is pushed through environment variables: `GO111MODULE`. Those knobs select module mode, workspace state, feature flags, or output locations.
- Key embedded data structures are the inline fixture files `vend/hello/hello.go`, `vend/hello/hello_test.go`, `vend/vendor/strings/msg.go`.

## Control Flow
1. Configure the scenario and invoke `go run` to drive the main behavior under test.
2. Check user-visible output, file mutations, and expected failures through the script harness assertions.
3. The run is closed out with `stdout` checks and `!`-prefixed expected failures, so most of the scenario’s value is in user-visible verification rather than setup alone.

## Dependencies
- The file is consumed by the `cmd/go` script test harness, so every line uses the txtar-like command language (`env`, `cd`, `stdout`, `stderr`, `cmpenv`, `grep`, `!` for expected failure, and fixture sections introduced by `-- path --`).
- Primary toolchain surface: `go run`.
- Scenario gating depends on environment knobs such as `GO111MODULE`.
- Non-`go` helpers used by the script include `env`, `cd`, `stdout`, so the test also depends on shell-visible filesystem or process behavior.
- The script embeds 3 fixture file(s): `vend/hello/hello.go`, `vend/hello/hello_test.go`, `vend/vendor/strings/msg.go`. That includes 3 Go source file(s), 0 module/workspace file(s), and 0 additional asset or helper file(s).

## Integration Points
- This script anchors the `run_vendor.txt` regression in the ``go run` package selection, executable naming, and workspace/vendor/module interactions` coverage area of `cmd/go`, so it serves as an executable behavioral contract rather than a reusable program module.
- Vendored fixture paths connect the scenario to vendor-mode import resolution and `vendor/modules.txt` maintenance.
- Embedded Go sources provide the package graph, tests, fuzz targets, examples, or main packages that trigger the specific loader/build behavior under scrutiny.
- Because the assertions inspect command output and sometimes built binaries or generated files, the scenario integrates package loading with build, execution, or metadata inspection paths.

## Risks
- Vendor manifest drift (`vendor/modules.txt`) can desynchronize package resolution, pruning, and reproducibility between module mode and vendor mode
- `go run` has to reconcile ad-hoc files, packages, and module/workspace state, so path or executable-name regressions show up quickly

## Test/Build Signals
- The script issues 1 direct `go` command invocation(s), mixing success paths with expected failures to pin both normal behavior and diagnostics.
- Observed outputs are validated with `stdout`, so the test is sensitive to exact text, regex shape, and file-content mutations.
- Inline fixtures make the script self-contained: 3 embedded file(s) are materialized before execution, so outcomes depend on the declared miniature package/module graph instead of ambient repository state.

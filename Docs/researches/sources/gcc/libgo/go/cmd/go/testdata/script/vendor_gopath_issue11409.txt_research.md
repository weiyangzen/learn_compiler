# Research: sources/gcc/libgo/go/cmd/go/testdata/script/vendor_gopath_issue11409.txt

## Purpose
This script test exercises GOPATH vendoring import resolution and vendor tree precedence. The scenario is driven primarily through `go build run_go.go` and adjacent assertions in the script harness. It acts as a regression fixture for `cmd/go`, encoding the command sequence and observable outcomes that should remain stable across future loader, module, workspace, vendor, build, or test-system changes.

## Important APIs/Data Structures
- The dominant command surface is `go build`; these are the `cmd/go` entry points whose behavior this script freezes.
- Important state is pushed through environment variables: `GO111MODULE`. Those knobs select module mode, workspace state, feature flags, or output locations.
- Key embedded data structures are the inline fixture files `run_go.go`, `vend/hello/hello.go`, `vend/vendor/strings/msg.go`.
- Feature guards such as `[!windows] [short] stop 'this test only applies to Windows'` define when the scenario is expected to run, avoiding false negatives on builders that intentionally lack the required capability.

## Control Flow
1. Configure the scenario and invoke `go build` to drive the main behavior under test.
2. Check user-visible output, file mutations, and expected failures through the script harness assertions.
3. The run is closed out with `stdout` checks and `!`-prefixed expected failures, so most of the scenario’s value is in user-visible verification rather than setup alone.

## Dependencies
- The file is consumed by the `cmd/go` script test harness, so every line uses the txtar-like command language (`env`, `cd`, `stdout`, `stderr`, `cmpenv`, `grep`, `!` for expected failure, and fixture sections introduced by `-- path --`).
- Primary toolchain surface: `go build`.
- Scenario gating depends on environment knobs such as `GO111MODULE` and skip/feature guards such as `[!windows] [short] stop 'this test only applies to Windows'`.
- Non-`go` helpers used by the script include `env`, `exec`, `stdout`, so the test also depends on shell-visible filesystem or process behavior.
- The script embeds 3 fixture file(s): `run_go.go`, `vend/hello/hello.go`, `vend/vendor/strings/msg.go`. That includes 3 Go source file(s), 0 module/workspace file(s), and 0 additional asset or helper file(s).

## Integration Points
- This script anchors the `vendor_gopath_issue11409.txt` regression in the `GOPATH vendoring import resolution and vendor tree precedence` coverage area of `cmd/go`, so it serves as an executable behavioral contract rather than a reusable program module.
- Vendored fixture paths connect the scenario to vendor-mode import resolution and `vendor/modules.txt` maintenance.
- Embedded Go sources provide the package graph, tests, fuzz targets, examples, or main packages that trigger the specific loader/build behavior under scrutiny.
- Because the assertions inspect command output and sometimes built binaries or generated files, the scenario integrates package loading with build, execution, or metadata inspection paths.

## Risks
- Vendor manifest drift (`vendor/modules.txt`) can desynchronize package resolution, pruning, and reproducibility between module mode and vendor mode

## Test/Build Signals
- Execution is gated by `[!windows] [short] stop 'this test only applies to Windows'`, which documents the builder features required for the assertions to be valid.
- The script issues 1 direct `go` command invocation(s), mixing success paths with expected failures to pin both normal behavior and diagnostics.
- Observed outputs are validated with `stdout`, so the test is sensitive to exact text, regex shape, and file-content mutations.
- Inline fixtures make the script self-contained: 3 embedded file(s) are materialized before execution, so outcomes depend on the declared miniature package/module graph instead of ambient repository state.

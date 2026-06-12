# Research: sources/gcc/libgo/go/cmd/go/testdata/script/test_vendor.txt

## Purpose
This script test exercises `go test` execution, filtering, caching, build failure, and reporting semantics. In GOPATH mode, vendored packages can replace std packages. It acts as a regression fixture for `cmd/go`, encoding the command sequence and observable outcomes that should remain stable across future loader, module, workspace, vendor, build, or test-system changes.

## Important APIs/Data Structures
- The dominant command surface is `go test`; these are the `cmd/go` entry points whose behavior this script freezes.
- Important state is pushed through environment variables: `GO111MODULE`. Those knobs select module mode, workspace state, feature flags, or output locations.
- Key embedded data structures are the inline fixture files `vend/hello/go.mod`, `vend/hello/hello.go`, `vend/hello/hello_test.go`, `vend/hello/hellox_test.go`, `vend/vendor/strings/msg.go`.

## Control Flow
1. In GOPATH mode, vendored packages can replace std packages.
2. In module mode, they cannot.
3. The run is closed out with `stdout`, `stderr` checks and `!`-prefixed expected failures, so most of the scenario’s value is in user-visible verification rather than setup alone.

## Dependencies
- The file is consumed by the `cmd/go` script test harness, so every line uses the txtar-like command language (`env`, `cd`, `stdout`, `stderr`, `cmpenv`, `grep`, `!` for expected failure, and fixture sections introduced by `-- path --`).
- Primary toolchain surface: `go test`.
- Scenario gating depends on environment knobs such as `GO111MODULE`.
- Non-`go` helpers used by the script include `env`, `cd`, `stdout`, `stderr`, so the test also depends on shell-visible filesystem or process behavior.
- The script embeds 5 fixture file(s): `vend/hello/go.mod`, `vend/hello/hello.go`, `vend/hello/hello_test.go`, `vend/hello/hellox_test.go`, `vend/vendor/strings/msg.go`. That includes 4 Go source file(s), 1 module/workspace file(s), and 0 additional asset or helper file(s).

## Integration Points
- This script anchors the `test_vendor.txt` regression in the ``go test` execution, filtering, caching, build failure, and reporting semantics` coverage area of `cmd/go`, so it serves as an executable behavioral contract rather than a reusable program module.
- Embedded `go.mod` or `go.work` fixtures integrate directly with module/workspace loading, letting the script observe version selection, replacement, and metadata rewrite behavior.
- Vendored fixture paths connect the scenario to vendor-mode import resolution and `vendor/modules.txt` maintenance.
- Embedded Go sources provide the package graph, tests, fuzz targets, examples, or main packages that trigger the specific loader/build behavior under scrutiny.
- Because the assertions inspect command output and sometimes built binaries or generated files, the scenario integrates package loading with build, execution, or metadata inspection paths.

## Risks
- Vendor manifest drift (`vendor/modules.txt`) can desynchronize package resolution, pruning, and reproducibility between module mode and vendor mode
- Test-runner regressions often surface as wrong exit codes, reordered output, cache misuse, or mismatches between package build failures and test result summaries

## Test/Build Signals
- The script issues 2 direct `go` command invocation(s), mixing success paths with expected failures to pin both normal behavior and diagnostics.
- Observed outputs are validated with `stdout`, `stderr`, so the test is sensitive to exact text, regex shape, and file-content mutations.
- Inline fixtures make the script self-contained: 5 embedded file(s) are materialized before execution, so outcomes depend on the declared miniature package/module graph instead of ambient repository state.

# Research: sources/gcc/libgo/go/cmd/go/testdata/script/vendor_import.txt

## Purpose
This script test exercises GOPATH vendoring import resolution and vendor tree precedence. The scenario is driven primarily through `go list -f  '{{.ImportPath}} {{.Imports}}' 'vend/...' 'vend/vendor/...' 'vend/x/vendor/...'` and adjacent assertions in the script harness. It acts as a regression fixture for `cmd/go`, encoding the command sequence and observable outcomes that should remain stable across future loader, module, workspace, vendor, build, or test-system changes.

## Important APIs/Data Structures
- The dominant command surface is `go list`; these are the `cmd/go` entry points whose behavior this script freezes.
- Important state is pushed through environment variables: `GO111MODULE`. Those knobs select module mode, workspace state, feature flags, or output locations.
- Key embedded data structures are the inline fixture files `want_vendor_imports.txt`, `vend/bad.go`, `vend/dir1/dir1.go`, `vend/good.go`, `vend/hello/hello.go`, `vend/hello/hello_test.go`, `vend/hello/hellox_test.go`, `vend/subdir/bad.go`, with additional fixtures extending the scenario.

## Control Flow
1. Configure the scenario and invoke `go list` to drive the main behavior under test.
2. Check user-visible output, file mutations, and expected failures through the script harness assertions.

## Dependencies
- The file is consumed by the `cmd/go` script test harness, so every line uses the txtar-like command language (`env`, `cd`, `stdout`, `stderr`, `cmpenv`, `grep`, `!` for expected failure, and fixture sections introduced by `-- path --`).
- Primary toolchain surface: `go list`.
- Scenario gating depends on environment knobs such as `GO111MODULE`.
- Non-`go` helpers used by the script include `env`, `cmp`, so the test also depends on shell-visible filesystem or process behavior.
- The script embeds 18 fixture file(s): `want_vendor_imports.txt`, `vend/bad.go`, `vend/dir1/dir1.go`, `vend/good.go`, `vend/hello/hello.go`, `vend/hello/hello_test.go`, plus 12 more fixture file(s). That includes 17 Go source file(s), 0 module/workspace file(s), and 1 additional asset or helper file(s).

## Integration Points
- This script anchors the `vendor_import.txt` regression in the `GOPATH vendoring import resolution and vendor tree precedence` coverage area of `cmd/go`, so it serves as an executable behavioral contract rather than a reusable program module.
- Vendored fixture paths connect the scenario to vendor-mode import resolution and `vendor/modules.txt` maintenance.
- Embedded Go sources provide the package graph, tests, fuzz targets, examples, or main packages that trigger the specific loader/build behavior under scrutiny.

## Risks
- Vendor manifest drift (`vendor/modules.txt`) can desynchronize package resolution, pruning, and reproducibility between module mode and vendor mode

## Test/Build Signals
- The script issues 1 direct `go` command invocation(s), mixing success paths with expected failures to pin both normal behavior and diagnostics.
- Inline fixtures make the script self-contained: 18 embedded file(s) are materialized before execution, so outcomes depend on the declared miniature package/module graph instead of ambient repository state.

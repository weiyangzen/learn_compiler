# Research: sources/gcc/libgo/go/cmd/go/testdata/script/vendor_import_missing.txt

## Purpose
This script test exercises GOPATH vendoring import resolution and vendor tree precedence. Missing package error message It acts as a regression fixture for `cmd/go`, encoding the command sequence and observable outcomes that should remain stable across future loader, module, workspace, vendor, build, or test-system changes.

## Important APIs/Data Structures
- The dominant command surface is `go build`; these are the `cmd/go` entry points whose behavior this script freezes.
- Key embedded data structures are the inline fixture files `vend/x/vendor/p/p/p.go`.

## Control Flow
1. Missing package error message

## Dependencies
- The file is consumed by the `cmd/go` script test harness, so every line uses the txtar-like command language (`env`, `cd`, `stdout`, `stderr`, `cmpenv`, `grep`, `!` for expected failure, and fixture sections introduced by `-- path --`).
- Primary toolchain surface: `go build`.
- The script embeds 1 fixture file(s): `vend/x/vendor/p/p/p.go`. That includes 1 Go source file(s), 0 module/workspace file(s), and 0 additional asset or helper file(s).

## Integration Points
- This script anchors the `vendor_import_missing.txt` regression in the `GOPATH vendoring import resolution and vendor tree precedence` coverage area of `cmd/go`, so it serves as an executable behavioral contract rather than a reusable program module.
- Vendored fixture paths connect the scenario to vendor-mode import resolution and `vendor/modules.txt` maintenance.
- Embedded Go sources provide the package graph, tests, fuzz targets, examples, or main packages that trigger the specific loader/build behavior under scrutiny.
- Because the assertions inspect command output and sometimes built binaries or generated files, the scenario integrates package loading with build, execution, or metadata inspection paths.

## Risks
- Vendor manifest drift (`vendor/modules.txt`) can desynchronize package resolution, pruning, and reproducibility between module mode and vendor mode

## Test/Build Signals
- The script issues 1 direct `go` command invocation(s), mixing success paths with expected failures to pin both normal behavior and diagnostics.
- Inline fixtures make the script self-contained: 1 embedded file(s) are materialized before execution, so outcomes depend on the declared miniature package/module graph instead of ambient repository state.

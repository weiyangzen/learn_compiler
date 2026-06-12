# Research: sources/gcc/libgo/go/cmd/go/testdata/script/mod_vendor_redundant_requirement.txt

## Purpose
This script test exercises module vendoring, `vendor/modules.txt`, and vendor-mode package resolution. 'go list -mod=vendor' should succeed even when go.mod contains redundant requirements. Verifies #47565. It acts as a regression fixture for `cmd/go`, encoding the command sequence and observable outcomes that should remain stable across future loader, module, workspace, vendor, build, or test-system changes.

## Important APIs/Data Structures
- The dominant command surface is `go list`; these are the `cmd/go` entry points whose behavior this script freezes.
- Key embedded data structures are the inline fixture files `go.mod`, `m/go.mod`, `m/m.go`, `use.go`, `vendor/example.com/m/m.go`, `vendor/modules.txt`.

## Control Flow
1. 'go list -mod=vendor' should succeed even when go.mod contains redundant requirements. Verifies #47565.

## Dependencies
- The file is consumed by the `cmd/go` script test harness, so every line uses the txtar-like command language (`env`, `cd`, `stdout`, `stderr`, `cmpenv`, `grep`, `!` for expected failure, and fixture sections introduced by `-- path --`).
- Primary toolchain surface: `go list`.
- The script embeds 6 fixture file(s): `go.mod`, `m/go.mod`, `m/m.go`, `use.go`, `vendor/example.com/m/m.go`, `vendor/modules.txt`. That includes 3 Go source file(s), 2 module/workspace file(s), and 1 additional asset or helper file(s).

## Integration Points
- This script anchors the `mod_vendor_redundant_requirement.txt` regression in the `module vendoring, `vendor/modules.txt`, and vendor-mode package resolution` coverage area of `cmd/go`, so it serves as an executable behavioral contract rather than a reusable program module.
- Embedded `go.mod` or `go.work` fixtures integrate directly with module/workspace loading, letting the script observe version selection, replacement, and metadata rewrite behavior.
- Vendored fixture paths connect the scenario to vendor-mode import resolution and `vendor/modules.txt` maintenance.
- Embedded Go sources provide the package graph, tests, fuzz targets, examples, or main packages that trigger the specific loader/build behavior under scrutiny.

## Risks
- Vendor manifest drift (`vendor/modules.txt`) can desynchronize package resolution, pruning, and reproducibility between module mode and vendor mode

## Test/Build Signals
- The script issues 1 direct `go` command invocation(s), mixing success paths with expected failures to pin both normal behavior and diagnostics.
- Inline fixtures make the script self-contained: 6 embedded file(s) are materialized before execution, so outcomes depend on the declared miniature package/module graph instead of ambient repository state.

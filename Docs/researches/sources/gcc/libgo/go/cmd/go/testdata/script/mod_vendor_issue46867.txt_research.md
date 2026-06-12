# Research: sources/gcc/libgo/go/cmd/go/testdata/script/mod_vendor_issue46867.txt

## Purpose
This script test exercises module vendoring, `vendor/modules.txt`, and vendor-mode package resolution. Regression test for golang.org/issue/46867: 'go mod vendor' on Windows attempted to open and copy files from directories outside of the module. It acts as a regression fixture for `cmd/go`, encoding the command sequence and observable outcomes that should remain stable across future loader, module, workspace, vendor, build, or test-system changes.

## Important APIs/Data Structures
- The dominant command surface is `go mod`; these are the `cmd/go` entry points whose behavior this script freezes.
- Key embedded data structures are the inline fixture files `subdir/go.mod`, `subdir/issue.go`, `subdir/m/go.mod`, `subdir/m/n/n.go`, `subdir/m/NOTICE`, `subdir/NOTICE`.

## Control Flow
1. Regression test for golang.org/issue/46867: 'go mod vendor' on Windows attempted to open and copy files from directories outside of the module.

## Dependencies
- The file is consumed by the `cmd/go` script test harness, so every line uses the txtar-like command language (`env`, `cd`, `stdout`, `stderr`, `cmpenv`, `grep`, `!` for expected failure, and fixture sections introduced by `-- path --`).
- Primary toolchain surface: `go mod`.
- Non-`go` helpers used by the script include `cd`, `exists`, so the test also depends on shell-visible filesystem or process behavior.
- The script embeds 6 fixture file(s): `subdir/go.mod`, `subdir/issue.go`, `subdir/m/go.mod`, `subdir/m/n/n.go`, `subdir/m/NOTICE`, `subdir/NOTICE`. That includes 2 Go source file(s), 2 module/workspace file(s), and 2 additional asset or helper file(s).

## Integration Points
- This script anchors the `mod_vendor_issue46867.txt` regression in the `module vendoring, `vendor/modules.txt`, and vendor-mode package resolution` coverage area of `cmd/go`, so it serves as an executable behavioral contract rather than a reusable program module.
- Embedded `go.mod` or `go.work` fixtures integrate directly with module/workspace loading, letting the script observe version selection, replacement, and metadata rewrite behavior.
- Embedded Go sources provide the package graph, tests, fuzz targets, examples, or main packages that trigger the specific loader/build behavior under scrutiny.

## Risks
- Vendor manifest drift (`vendor/modules.txt`) can desynchronize package resolution, pruning, and reproducibility between module mode and vendor mode

## Test/Build Signals
- The script issues 1 direct `go` command invocation(s), mixing success paths with expected failures to pin both normal behavior and diagnostics.
- Inline fixtures make the script self-contained: 6 embedded file(s) are materialized before execution, so outcomes depend on the declared miniature package/module graph instead of ambient repository state.

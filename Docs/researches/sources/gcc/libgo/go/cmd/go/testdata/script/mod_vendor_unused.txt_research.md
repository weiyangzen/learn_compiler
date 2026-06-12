# Research: sources/gcc/libgo/go/cmd/go/testdata/script/mod_vendor_unused.txt

## Purpose
This script test exercises module vendoring, `vendor/modules.txt`, and vendor-mode package resolution. Auxiliary test for inclusion of otherwise-unused replacements in vendor/modules.txt for golang.org/issue/33848. We need metadata about replacements in order to verify that modules.txt remains in sync with the main module's go.mod file. It acts as a regression fixture for `cmd/go`, encoding the command sequence and observable outcomes that should remain stable across future loader, module, workspace, vendor, build, or test-system changes.

## Important APIs/Data Structures
- The dominant command surface is `go mod`; these are the `cmd/go` entry points whose behavior this script freezes.
- Important state is pushed through environment variables: `GO111MODULE`. Those knobs select module mode, workspace state, feature flags, or output locations.
- Key embedded data structures are the inline fixture files `go.mod`, `foo.go`, `a/go.mod`, `a/a.go`, `b1/go.mod`, `b2/go.mod`, `c/go.mod`, `d1/go.mod`, with additional fixtures extending the scenario.

## Control Flow
1. Auxiliary test for inclusion of otherwise-unused replacements in vendor/modules.txt for golang.org/issue/33848. We need metadata about replacements in order to verify that modules.txt remains in sync with the main module's go.mod file.

## Dependencies
- The file is consumed by the `cmd/go` script test harness, so every line uses the txtar-like command language (`env`, `cd`, `stdout`, `stderr`, `cmpenv`, `grep`, `!` for expected failure, and fixture sections introduced by `-- path --`).
- Primary toolchain surface: `go mod`.
- Scenario gating depends on environment knobs such as `GO111MODULE`.
- Non-`go` helpers used by the script include `env`, `cmp`, so the test also depends on shell-visible filesystem or process behavior.
- The script embeds 12 fixture file(s): `go.mod`, `foo.go`, `a/go.mod`, `a/a.go`, `b1/go.mod`, `b2/go.mod`, plus 6 more fixture file(s). That includes 4 Go source file(s), 7 module/workspace file(s), and 1 additional asset or helper file(s).

## Integration Points
- This script anchors the `mod_vendor_unused.txt` regression in the `module vendoring, `vendor/modules.txt`, and vendor-mode package resolution` coverage area of `cmd/go`, so it serves as an executable behavioral contract rather than a reusable program module.
- Embedded `go.mod` or `go.work` fixtures integrate directly with module/workspace loading, letting the script observe version selection, replacement, and metadata rewrite behavior.
- Embedded Go sources provide the package graph, tests, fuzz targets, examples, or main packages that trigger the specific loader/build behavior under scrutiny.

## Risks
- Vendor manifest drift (`vendor/modules.txt`) can desynchronize package resolution, pruning, and reproducibility between module mode and vendor mode

## Test/Build Signals
- The script issues 1 direct `go` command invocation(s), mixing success paths with expected failures to pin both normal behavior and diagnostics.
- Inline fixtures make the script self-contained: 12 embedded file(s) are materialized before execution, so outcomes depend on the declared miniature package/module graph instead of ambient repository state.

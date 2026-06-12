# Research: sources/gcc/libgo/go/cmd/go/testdata/script/mod_vendor_embed.txt

## Purpose
This script test exercises module vendoring, `vendor/modules.txt`, and vendor-mode package resolution. matchPotentialSourceFile prunes out tests and unbuilt code. Make sure that they are vendored if they are embedded files. It acts as a regression fixture for `cmd/go`, encoding the command sequence and observable outcomes that should remain stable across future loader, module, workspace, vendor, build, or test-system changes.

## Important APIs/Data Structures
- The dominant command surface is `go mod`; these are the `cmd/go` entry points whose behavior this script freezes.
- Key embedded data structures are the inline fixture files `go.mod`, `foo.go`, `a/go.mod`, `a/a.go`, `a/a_test.go`, `a/a_x_test.go`, `a/samedir_embed.txt`, `a/subdir/embed.txt`, with additional fixtures extending the scenario.

## Control Flow
1. matchPotentialSourceFile prunes out tests and unbuilt code. Make sure that they are vendored if they are embedded files.
2. The run is closed out with `stderr` checks and `!`-prefixed expected failures, so most of the scenario’s value is in user-visible verification rather than setup alone.

## Dependencies
- The file is consumed by the `cmd/go` script test harness, so every line uses the txtar-like command language (`env`, `cd`, `stdout`, `stderr`, `cmpenv`, `grep`, `!` for expected failure, and fixture sections introduced by `-- path --`).
- Primary toolchain surface: `go mod`.
- Non-`go` helpers used by the script include `cmp`, `cd`, `stderr`, `exists`, so the test also depends on shell-visible filesystem or process behavior.
- The script embeds 26 fixture file(s): `go.mod`, `foo.go`, `a/go.mod`, `a/a.go`, `a/a_test.go`, `a/a_x_test.go`, plus 20 more fixture file(s). That includes 14 Go source file(s), 8 module/workspace file(s), and 4 additional asset or helper file(s).

## Integration Points
- This script anchors the `mod_vendor_embed.txt` regression in the `module vendoring, `vendor/modules.txt`, and vendor-mode package resolution` coverage area of `cmd/go`, so it serves as an executable behavioral contract rather than a reusable program module.
- Embedded `go.mod` or `go.work` fixtures integrate directly with module/workspace loading, letting the script observe version selection, replacement, and metadata rewrite behavior.
- Embedded Go sources provide the package graph, tests, fuzz targets, examples, or main packages that trigger the specific loader/build behavior under scrutiny.

## Risks
- Vendor manifest drift (`vendor/modules.txt`) can desynchronize package resolution, pruning, and reproducibility between module mode and vendor mode

## Test/Build Signals
- The script issues 4 direct `go` command invocation(s), mixing success paths with expected failures to pin both normal behavior and diagnostics.
- Observed outputs are validated with `stderr`, so the test is sensitive to exact text, regex shape, and file-content mutations.
- Inline fixtures make the script self-contained: 26 embedded file(s) are materialized before execution, so outcomes depend on the declared miniature package/module graph instead of ambient repository state.

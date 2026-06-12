# Research: sources/gcc/libgo/go/cmd/go/testdata/script/mod_vendor_trimpath.txt

## Purpose
This script test exercises module vendoring, `vendor/modules.txt`, and vendor-mode package resolution. Check that when -trimpath and -mod=vendor are used together, paths in vendored packages are properly trimmed. Verifies golang.org/issue/36566. It acts as a regression fixture for `cmd/go`, encoding the command sequence and observable outcomes that should remain stable across future loader, module, workspace, vendor, build, or test-system changes.

## Important APIs/Data Structures
- The dominant command surface is `go mod`, `go list`, `go run`; these are the `cmd/go` entry points whose behavior this script freezes.
- Key embedded data structures are the inline fixture files `go.mod`, `go.sum`, `main.go`.
- Feature guards such as `[short] skip` define when the scenario is expected to run, avoiding false negatives on builders that intentionally lack the required capability.

## Control Flow
1. Check that when -trimpath and -mod=vendor are used together, paths in vendored packages are properly trimmed. Verifies golang.org/issue/36566.
2. Only the main module has a root directory in vendor mode.
3. The program prints a file name from a vendored package. Without -trimpath, the name should include the vendor directory.
4. The run is closed out with `stdout` checks and `!`-prefixed expected failures, so most of the scenario’s value is in user-visible verification rather than setup alone.

## Dependencies
- The file is consumed by the `cmd/go` script test harness, so every line uses the txtar-like command language (`env`, `cd`, `stdout`, `stderr`, `cmpenv`, `grep`, `!` for expected failure, and fixture sections introduced by `-- path --`).
- Primary toolchain surface: `go mod`, `go list`, `go run`.
- Scenario gating depends on skip/feature guards such as `[short] skip`.
- Non-`go` helpers used by the script include `stdout`, so the test also depends on shell-visible filesystem or process behavior.
- The script embeds 3 fixture file(s): `go.mod`, `go.sum`, `main.go`. That includes 1 Go source file(s), 1 module/workspace file(s), and 1 additional asset or helper file(s).

## Integration Points
- This script anchors the `mod_vendor_trimpath.txt` regression in the `module vendoring, `vendor/modules.txt`, and vendor-mode package resolution` coverage area of `cmd/go`, so it serves as an executable behavioral contract rather than a reusable program module.
- Embedded `go.mod` or `go.work` fixtures integrate directly with module/workspace loading, letting the script observe version selection, replacement, and metadata rewrite behavior.
- Embedded Go sources provide the package graph, tests, fuzz targets, examples, or main packages that trigger the specific loader/build behavior under scrutiny.
- Because the assertions inspect command output and sometimes built binaries or generated files, the scenario integrates package loading with build, execution, or metadata inspection paths.

## Risks
- Vendor manifest drift (`vendor/modules.txt`) can desynchronize package resolution, pruning, and reproducibility between module mode and vendor mode
- Path leaks break reproducibility and can expose host paths that trimpath is supposed to erase

## Test/Build Signals
- Execution is gated by `[short] skip`, which documents the builder features required for the assertions to be valid.
- The script issues 6 direct `go` command invocation(s), mixing success paths with expected failures to pin both normal behavior and diagnostics.
- Observed outputs are validated with `stdout`, so the test is sensitive to exact text, regex shape, and file-content mutations.
- Inline fixtures make the script self-contained: 3 embedded file(s) are materialized before execution, so outcomes depend on the declared miniature package/module graph instead of ambient repository state.

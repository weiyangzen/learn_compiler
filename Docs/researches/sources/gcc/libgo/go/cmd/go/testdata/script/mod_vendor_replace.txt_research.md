# Research: sources/gcc/libgo/go/cmd/go/testdata/script/mod_vendor_replace.txt

## Purpose
This script test exercises module vendoring, `vendor/modules.txt`, and vendor-mode package resolution. Before vendoring, we expect to see the original directory. It acts as a regression fixture for `cmd/go`, encoding the command sequence and observable outcomes that should remain stable across future loader, module, workspace, vendor, build, or test-system changes.

## Important APIs/Data Structures
- The dominant command surface is `go list`, `go mod`; these are the `cmd/go` entry points whose behavior this script freezes.
- Important state is pushed through environment variables: `GO111MODULE`. Those knobs select module mode, workspace state, feature flags, or output locations.
- Key embedded data structures are the inline fixture files `go.mod`, `imports.go`, `local/not-rsc.io/quote/v3/go.mod`, `local/not-rsc.io/quote/v3/quote.go`, `multiple-paths/main.go`, `multiple-paths/go.mod`, `multiple-paths/go.sum`.

## Control Flow
1. Before vendoring, we expect to see the original directory.
2. Since all dependencies are replaced, 'go mod vendor' should not have to download anything from the network.
3. After vendoring, we expect to see the replacement in the vendor directory, without attempting to look up the non-replaced version.
4. The run is closed out with `stdout`, `stderr` checks and `!`-prefixed expected failures, so most of the scenario’s value is in user-visible verification rather than setup alone.

## Dependencies
- The file is consumed by the `cmd/go` script test harness, so every line uses the txtar-like command language (`env`, `cd`, `stdout`, `stderr`, `cmpenv`, `grep`, `!` for expected failure, and fixture sections introduced by `-- path --`).
- Primary toolchain surface: `go list`, `go mod`.
- Scenario gating depends on environment knobs such as `GO111MODULE`.
- Non-`go` helpers used by the script include `env`, `stdout`, `stderr`, `cmp`, `cd`, so the test also depends on shell-visible filesystem or process behavior.
- The script embeds 7 fixture file(s): `go.mod`, `imports.go`, `local/not-rsc.io/quote/v3/go.mod`, `local/not-rsc.io/quote/v3/quote.go`, `multiple-paths/main.go`, `multiple-paths/go.mod`, plus 1 more fixture file(s). That includes 3 Go source file(s), 3 module/workspace file(s), and 1 additional asset or helper file(s).

## Integration Points
- This script anchors the `mod_vendor_replace.txt` regression in the `module vendoring, `vendor/modules.txt`, and vendor-mode package resolution` coverage area of `cmd/go`, so it serves as an executable behavioral contract rather than a reusable program module.
- Embedded `go.mod` or `go.work` fixtures integrate directly with module/workspace loading, letting the script observe version selection, replacement, and metadata rewrite behavior.
- Embedded Go sources provide the package graph, tests, fuzz targets, examples, or main packages that trigger the specific loader/build behavior under scrutiny.

## Risks
- Replacement edges can diverge from the original module graph, so regressions usually show up as missing indirect requirements, inconsistent `go list -m all` output, or duplicate-path conflicts
- Vendor manifest drift (`vendor/modules.txt`) can desynchronize package resolution, pruning, and reproducibility between module mode and vendor mode

## Test/Build Signals
- The script issues 5 direct `go` command invocation(s), mixing success paths with expected failures to pin both normal behavior and diagnostics.
- Observed outputs are validated with `stdout`, `stderr`, so the test is sensitive to exact text, regex shape, and file-content mutations.
- Inline fixtures make the script self-contained: 7 embedded file(s) are materialized before execution, so outcomes depend on the declared miniature package/module graph instead of ambient repository state.

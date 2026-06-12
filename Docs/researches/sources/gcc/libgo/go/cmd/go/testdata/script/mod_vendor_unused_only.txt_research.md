# Research: sources/gcc/libgo/go/cmd/go/testdata/script/mod_vendor_unused_only.txt

## Purpose
This script test exercises module vendoring, `vendor/modules.txt`, and vendor-mode package resolution. Ensure that we generate a vendor/modules.txt file even when the only requirements in go.mod are unused.  Regression test for golang.org/issue/36580 It acts as a regression fixture for `cmd/go`, encoding the command sequence and observable outcomes that should remain stable across future loader, module, workspace, vendor, build, or test-system changes.

## Important APIs/Data Structures
- The dominant command surface is `go mod`; these are the `cmd/go` entry points whose behavior this script freezes.
- Important state is pushed through environment variables: `GO111MODULE`. Those knobs select module mode, workspace state, feature flags, or output locations.
- Key embedded data structures are the inline fixture files `go.mod`, `go.sum`, `go1.14-modules.txt`.

## Control Flow
1. Ensure that we generate a vendor/modules.txt file even when the only requirements in go.mod are unused.  Regression test for golang.org/issue/36580

## Dependencies
- The file is consumed by the `cmd/go` script test harness, so every line uses the txtar-like command language (`env`, `cd`, `stdout`, `stderr`, `cmpenv`, `grep`, `!` for expected failure, and fixture sections introduced by `-- path --`).
- Primary toolchain surface: `go mod`.
- Scenario gating depends on environment knobs such as `GO111MODULE`.
- Non-`go` helpers used by the script include `env`, `cmp`, so the test also depends on shell-visible filesystem or process behavior.
- The script embeds 3 fixture file(s): `go.mod`, `go.sum`, `go1.14-modules.txt`. That includes 0 Go source file(s), 1 module/workspace file(s), and 2 additional asset or helper file(s).

## Integration Points
- This script anchors the `mod_vendor_unused_only.txt` regression in the `module vendoring, `vendor/modules.txt`, and vendor-mode package resolution` coverage area of `cmd/go`, so it serves as an executable behavioral contract rather than a reusable program module.
- Embedded `go.mod` or `go.work` fixtures integrate directly with module/workspace loading, letting the script observe version selection, replacement, and metadata rewrite behavior.

## Risks
- Vendor manifest drift (`vendor/modules.txt`) can desynchronize package resolution, pruning, and reproducibility between module mode and vendor mode

## Test/Build Signals
- The script issues 1 direct `go` command invocation(s), mixing success paths with expected failures to pin both normal behavior and diagnostics.
- Inline fixtures make the script self-contained: 3 embedded file(s) are materialized before execution, so outcomes depend on the declared miniature package/module graph instead of ambient repository state.

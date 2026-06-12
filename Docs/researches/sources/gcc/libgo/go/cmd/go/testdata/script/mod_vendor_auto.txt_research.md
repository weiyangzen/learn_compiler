# Research: sources/gcc/libgo/go/cmd/go/testdata/script/mod_vendor_auto.txt

## Purpose
This script test exercises module vendoring, `vendor/modules.txt`, and vendor-mode package resolution. Integration test for golang.org/issue/33848: automatically check and use vendored packages. It acts as a regression fixture for `cmd/go`, encoding the command sequence and observable outcomes that should remain stable across future loader, module, workspace, vendor, build, or test-system changes.

## Important APIs/Data Structures
- The dominant command surface is `go list`, `go mod`, `go get`; these are the `cmd/go` entry points whose behavior this script freezes.
- Important state is pushed through environment variables: `GO111MODULE`, `GOFLAGS`. Those knobs select module mode, workspace state, feature flags, or output locations.
- Key embedded data structures are the inline fixture files `$WORK/auto/go.mod`, `$WORK/auto/tools.go`, `$WORK/auto/auto.go`, `$WORK/auto/replacement-version/go.mod`, `$WORK/auto/replacement-version/version.go`, `$WORK/modules-1.14.txt`, `$WORK/modules-1.13.txt`, `$WORK/modules-bad-1.13.txt`, with additional fixtures extending the scenario.
- Feature guards such as `[short] skip` define when the scenario is expected to run, avoiding false negatives on builders that intentionally lack the required capability.

## Control Flow
1. Integration test for golang.org/issue/33848: automatically check and use vendored packages.
2. An explicit -mod=vendor should force use of the vendor directory.
3. An explicit -mod=mod should force the vendor directory to be ignored.
4. The run is closed out with `stdout`, `stderr` checks and `!`-prefixed expected failures, so most of the scenario’s value is in user-visible verification rather than setup alone.

## Dependencies
- The file is consumed by the `cmd/go` script test harness, so every line uses the txtar-like command language (`env`, `cd`, `stdout`, `stderr`, `cmpenv`, `grep`, `!` for expected failure, and fixture sections introduced by `-- path --`).
- Primary toolchain surface: `go list`, `go mod`, `go get`.
- Scenario gating depends on environment knobs such as `GO111MODULE`, `GOFLAGS` and skip/feature guards such as `[short] skip`.
- Non-`go` helpers used by the script include `env`, `cd`, `cp`, `stdout`, `stderr`, `rm`, `cmp`, so the test also depends on shell-visible filesystem or process behavior.
- The script embeds 11 fixture file(s): `$WORK/auto/go.mod`, `$WORK/auto/tools.go`, `$WORK/auto/auto.go`, `$WORK/auto/replacement-version/go.mod`, `$WORK/auto/replacement-version/version.go`, `$WORK/modules-1.14.txt`, plus 5 more fixture file(s). That includes 5 Go source file(s), 3 module/workspace file(s), and 3 additional asset or helper file(s).

## Integration Points
- This script anchors the `mod_vendor_auto.txt` regression in the `module vendoring, `vendor/modules.txt`, and vendor-mode package resolution` coverage area of `cmd/go`, so it serves as an executable behavioral contract rather than a reusable program module.
- Embedded `go.mod` or `go.work` fixtures integrate directly with module/workspace loading, letting the script observe version selection, replacement, and metadata rewrite behavior.
- Vendored fixture paths connect the scenario to vendor-mode import resolution and `vendor/modules.txt` maintenance.
- Embedded Go sources provide the package graph, tests, fuzz targets, examples, or main packages that trigger the specific loader/build behavior under scrutiny.

## Risks
- Vendor manifest drift (`vendor/modules.txt`) can desynchronize package resolution, pruning, and reproducibility between module mode and vendor mode

## Test/Build Signals
- Execution is gated by `[short] skip`, which documents the builder features required for the assertions to be valid.
- The script issues 34 direct `go` command invocation(s), mixing success paths with expected failures to pin both normal behavior and diagnostics.
- Observed outputs are validated with `stdout`, `stderr`, so the test is sensitive to exact text, regex shape, and file-content mutations.
- Inline fixtures make the script self-contained: 11 embedded file(s) are materialized before execution, so outcomes depend on the declared miniature package/module graph instead of ambient repository state.

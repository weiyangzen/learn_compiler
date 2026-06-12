# Research: sources/gcc/libgo/go/cmd/go/testdata/script/std_vendor.txt

## Purpose
This script test exercises standard-library behavior when vendored dependencies are present. 'go list' should report imports from _test.go in the TestImports field. It acts as a regression fixture for `cmd/go`, encoding the command sequence and observable outcomes that should remain stable across future loader, module, workspace, vendor, build, or test-system changes.

## Important APIs/Data Structures
- The dominant command surface is `go list`, `go build`; these are the `cmd/go` entry points whose behavior this script freezes.
- Important state is pushed through environment variables: `GO111MODULE`. Those knobs select module mode, workspace state, feature flags, or output locations.
- Key embedded data structures are the inline fixture files `go.mod`, `x.go`, `x_test.go`, `broken/go.mod`, `broken/http.go`.
- Feature guards such as `[!gc] skip` define when the scenario is expected to run, avoiding false negatives on builders that intentionally lack the required capability.

## Control Flow
1. 'go list' should report imports from _test.go in the TestImports field.
2. 'go list' should report standard-vendored packages by path.
3. 'go list -test' should report vendored transitive dependencies of _test.go imports in the Deps field, with a 'vendor' prefix on their import paths.
4. The run is closed out with `stdout`, `stderr` checks and `!`-prefixed expected failures, so most of the scenario’s value is in user-visible verification rather than setup alone.

## Dependencies
- The file is consumed by the `cmd/go` script test harness, so every line uses the txtar-like command language (`env`, `cd`, `stdout`, `stderr`, `cmpenv`, `grep`, `!` for expected failure, and fixture sections introduced by `-- path --`).
- Primary toolchain surface: `go list`, `go build`.
- Scenario gating depends on environment knobs such as `GO111MODULE` and skip/feature guards such as `[!gc] skip`.
- Non-`go` helpers used by the script include `env`, `stdout`, `cd`, `stderr`, so the test also depends on shell-visible filesystem or process behavior.
- The script embeds 5 fixture file(s): `go.mod`, `x.go`, `x_test.go`, `broken/go.mod`, `broken/http.go`. That includes 3 Go source file(s), 2 module/workspace file(s), and 0 additional asset or helper file(s).

## Integration Points
- This script anchors the `std_vendor.txt` regression in the `standard-library behavior when vendored dependencies are present` coverage area of `cmd/go`, so it serves as an executable behavioral contract rather than a reusable program module.
- Embedded `go.mod` or `go.work` fixtures integrate directly with module/workspace loading, letting the script observe version selection, replacement, and metadata rewrite behavior.
- Embedded Go sources provide the package graph, tests, fuzz targets, examples, or main packages that trigger the specific loader/build behavior under scrutiny.
- Because the assertions inspect command output and sometimes built binaries or generated files, the scenario integrates package loading with build, execution, or metadata inspection paths.

## Risks
- Vendor manifest drift (`vendor/modules.txt`) can desynchronize package resolution, pruning, and reproducibility between module mode and vendor mode

## Test/Build Signals
- Execution is gated by `[!gc] skip`, which documents the builder features required for the assertions to be valid.
- The script issues 4 direct `go` command invocation(s), mixing success paths with expected failures to pin both normal behavior and diagnostics.
- Observed outputs are validated with `stdout`, `stderr`, so the test is sensitive to exact text, regex shape, and file-content mutations.
- Inline fixtures make the script self-contained: 5 embedded file(s) are materialized before execution, so outcomes depend on the declared miniature package/module graph instead of ambient repository state.

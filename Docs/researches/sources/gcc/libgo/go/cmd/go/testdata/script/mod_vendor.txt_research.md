# Research: sources/gcc/libgo/go/cmd/go/testdata/script/mod_vendor.txt

## Purpose
This script test exercises module vendoring, `vendor/modules.txt`, and vendor-mode package resolution. Without vendoring, a build should succeed unless -mod=vendor is set. It acts as a regression fixture for `cmd/go`, encoding the command sequence and observable outcomes that should remain stable across future loader, module, workspace, vendor, build, or test-system changes.

## Important APIs/Data Structures
- The dominant command surface is `go list`, `go mod`, `go build`, `go test`, `go fmt`; these are the `cmd/go` entry points whose behavior this script freezes.
- Important state is pushed through environment variables: `GO111MODULE`, `GOFLAGS`. Those knobs select module mode, workspace state, feature flags, or output locations.
- Key embedded data structures are the inline fixture files `go.mod`, `a/foo/AUTHORS.txt`, `a/foo/CONTRIBUTORS`, `a/foo/LICENSE`, `a/foo/PATENTS`, `a/foo/COPYING`, `a/foo/COPYLEFT`, `a/foo/licensed-to-kill`, with additional fixtures extending the scenario.
- Feature guards such as `[!short] go build`, `[!short] ! go build -mod=vendor`, `[short] stop` define when the scenario is expected to run, avoiding false negatives on builders that intentionally lack the required capability.

## Control Flow
1. Without vendoring, a build should succeed unless -mod=vendor is set.
2. Without vendoring, 'go list' should report the replacement directory for a package in a replaced module.
3. 'go mod vendor' should copy all replaced modules to the vendor directory.
4. The run is closed out with `stdout`, `stderr`, `grep` checks and `!`-prefixed expected failures, so most of the scenario’s value is in user-visible verification rather than setup alone.

## Dependencies
- The file is consumed by the `cmd/go` script test harness, so every line uses the txtar-like command language (`env`, `cd`, `stdout`, `stderr`, `cmpenv`, `grep`, `!` for expected failure, and fixture sections introduced by `-- path --`).
- Primary toolchain surface: `go list`, `go mod`, `go build`, `go test`, `go fmt`.
- Scenario gating depends on environment knobs such as `GO111MODULE`, `GOFLAGS` and skip/feature guards such as `[!short] go build`, `[!short] ! go build -mod=vendor`, `[short] stop`.
- Non-`go` helpers used by the script include `env`, `stdout`, `stderr`, `grep`, `exists`, `mkdir`, `cd`, so the test also depends on shell-visible filesystem or process behavior.
- The script embeds 55 fixture file(s): `go.mod`, `a/foo/AUTHORS.txt`, `a/foo/CONTRIBUTORS`, `a/foo/LICENSE`, `a/foo/PATENTS`, `a/foo/COPYING`, plus 49 more fixture file(s). That includes 28 Go source file(s), 11 module/workspace file(s), and 16 additional asset or helper file(s).

## Integration Points
- This script anchors the `mod_vendor.txt` regression in the `module vendoring, `vendor/modules.txt`, and vendor-mode package resolution` coverage area of `cmd/go`, so it serves as an executable behavioral contract rather than a reusable program module.
- Embedded `go.mod` or `go.work` fixtures integrate directly with module/workspace loading, letting the script observe version selection, replacement, and metadata rewrite behavior.
- Embedded Go sources provide the package graph, tests, fuzz targets, examples, or main packages that trigger the specific loader/build behavior under scrutiny.
- Because the assertions inspect command output and sometimes built binaries or generated files, the scenario integrates package loading with build, execution, or metadata inspection paths.

## Risks
- Vendor manifest drift (`vendor/modules.txt`) can desynchronize package resolution, pruning, and reproducibility between module mode and vendor mode

## Test/Build Signals
- Execution is gated by `[!short] go build`, `[!short] ! go build -mod=vendor`, `[short] stop`, which documents the builder features required for the assertions to be valid.
- The script issues 24 direct `go` command invocation(s), mixing success paths with expected failures to pin both normal behavior and diagnostics.
- Observed outputs are validated with `stdout`, `stderr`, `grep`, so the test is sensitive to exact text, regex shape, and file-content mutations.
- Inline fixtures make the script self-contained: 55 embedded file(s) are materialized before execution, so outcomes depend on the declared miniature package/module graph instead of ambient repository state.

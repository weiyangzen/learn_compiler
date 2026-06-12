# Research: sources/gcc/libgo/go/cmd/go/testdata/script/version.txt

## Purpose
This script test exercises `go version` and embedded build/version metadata reporting. Without arguments, we just print Go's own version. It acts as a regression fixture for `cmd/go`, encoding the command sequence and observable outcomes that should remain stable across future loader, module, workspace, vendor, build, or test-system changes.

## Important APIs/Data Structures
- The dominant command surface is `go version`, `go build`, `go get`; these are the `cmd/go` entry points whose behavior this script freezes.
- Important state is pushed through environment variables: `GOFLAGS`, `GO111MODULE`. Those knobs select module mode, workspace state, feature flags, or output locations.
- Key embedded data structures are the inline fixture files `go.mod`, `empty.go`.
- Feature guards such as `[cgo] go build -ldflags=-linkmode=external empty.go`, `[cgo] go version empty$GOEXE`, `[short] skip`, `[!buildmode:pie] stop` define when the scenario is expected to run, avoiding false negatives on builders that intentionally lack the required capability.

## Control Flow
1. Without arguments, we just print Go's own version.
2. Flags without files, or paths to misisng files, should error.
3. Neither of the two flags above should be an issue via GOFLAGS.
4. The run is closed out with `stdout`, `stderr` checks and `!`-prefixed expected failures, so most of the scenario’s value is in user-visible verification rather than setup alone.

## Dependencies
- The file is consumed by the `cmd/go` script test harness, so every line uses the txtar-like command language (`env`, `cd`, `stdout`, `stderr`, `cmpenv`, `grep`, `!` for expected failure, and fixture sections introduced by `-- path --`).
- Primary toolchain surface: `go version`, `go build`, `go get`.
- Scenario gating depends on environment knobs such as `GOFLAGS`, `GO111MODULE` and skip/feature guards such as `[cgo] go build -ldflags=-linkmode=external empty.go`, `[cgo] go version empty$GOEXE`, `[short] skip`, `[!buildmode:pie] stop`.
- Non-`go` helpers used by the script include `stdout`, `stderr`, `env`, so the test also depends on shell-visible filesystem or process behavior.
- The script embeds 2 fixture file(s): `go.mod`, `empty.go`. That includes 1 Go source file(s), 1 module/workspace file(s), and 0 additional asset or helper file(s).

## Integration Points
- This script anchors the `version.txt` regression in the ``go version` and embedded build/version metadata reporting` coverage area of `cmd/go`, so it serves as an executable behavioral contract rather than a reusable program module.
- Embedded `go.mod` or `go.work` fixtures integrate directly with module/workspace loading, letting the script observe version selection, replacement, and metadata rewrite behavior.
- Embedded Go sources provide the package graph, tests, fuzz targets, examples, or main packages that trigger the specific loader/build behavior under scrutiny.
- Because the assertions inspect command output and sometimes built binaries or generated files, the scenario integrates package loading with build, execution, or metadata inspection paths.

## Risks
- The scenario is regression-oriented, so the main risk is subtle divergence between the script harness assertions and actual `cmd/go` behavior after loader, resolver, or build-graph changes

## Test/Build Signals
- Execution is gated by `[cgo] go build -ldflags=-linkmode=external empty.go`, `[cgo] go version empty$GOEXE`, `[short] skip`, `[!buildmode:pie] stop`, which documents the builder features required for the assertions to be valid.
- The script issues 19 direct `go` command invocation(s), mixing success paths with expected failures to pin both normal behavior and diagnostics.
- Observed outputs are validated with `stdout`, `stderr`, so the test is sensitive to exact text, regex shape, and file-content mutations.
- Inline fixtures make the script self-contained: 2 embedded file(s) are materialized before execution, so outcomes depend on the declared miniature package/module graph instead of ambient repository state.

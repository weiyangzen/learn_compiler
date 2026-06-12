# Research: sources/gcc/libgo/go/cmd/go/testdata/script/modfile_flag.txt

## Purpose
This script test exercises `-modfile` alternate module-file loading and mutation rules. Tests the behavior of the -modfile flag in commands that support it. The go.mod file exists but should not be read or written. Same with go.sum. It acts as a regression fixture for `cmd/go`, encoding the command sequence and observable outcomes that should remain stable across future loader, module, workspace, vendor, build, or test-system changes.

## Important APIs/Data Structures
- The dominant command surface is `go mod`, `go env`, `go list`, `go build`, `go test`, `go get`, `go generate`; these are the `cmd/go` entry points whose behavior this script freezes.
- Important state is pushed through environment variables: `GOFLAGS`, `OLD_GOFLAGS`. Those knobs select module mode, workspace state, feature flags, or output locations.
- Key embedded data structures are the inline fixture files `go.mod`, `go.sum`, `use.go`, `gen.go`.

## Control Flow
1. Tests the behavior of the -modfile flag in commands that support it. The go.mod file exists but should not be read or written. Same with go.sum.
2. go mod init should create a new file, even though go.mod already exists.
3. 'go env GOMOD' should print the path to the real file. 'go env' does not recognize the '-modfile' flag.
4. The run is closed out with `stdout`, `stderr`, `grep` checks and `!`-prefixed expected failures, so most of the scenario’s value is in user-visible verification rather than setup alone.

## Dependencies
- The file is consumed by the `cmd/go` script test harness, so every line uses the txtar-like command language (`env`, `cd`, `stdout`, `stderr`, `cmpenv`, `grep`, `!` for expected failure, and fixture sections introduced by `-- path --`).
- Primary toolchain surface: `go mod`, `go env`, `go list`, `go build`, `go test`, `go get`, `go generate`.
- Scenario gating depends on environment knobs such as `GOFLAGS`, `OLD_GOFLAGS`.
- Non-`go` helpers used by the script include `env`, `cp`, `grep`, `stdout`, `exists`, `rm`, `cmp`, `stderr`, so the test also depends on shell-visible filesystem or process behavior.
- The script embeds 4 fixture file(s): `go.mod`, `go.sum`, `use.go`, `gen.go`. That includes 2 Go source file(s), 1 module/workspace file(s), and 1 additional asset or helper file(s).

## Integration Points
- This script anchors the `modfile_flag.txt` regression in the ``-modfile` alternate module-file loading and mutation rules` coverage area of `cmd/go`, so it serves as an executable behavioral contract rather than a reusable program module.
- Embedded `go.mod` or `go.work` fixtures integrate directly with module/workspace loading, letting the script observe version selection, replacement, and metadata rewrite behavior.
- Embedded Go sources provide the package graph, tests, fuzz targets, examples, or main packages that trigger the specific loader/build behavior under scrutiny.
- Because the assertions inspect command output and sometimes built binaries or generated files, the scenario integrates package loading with build, execution, or metadata inspection paths.

## Risks
- The scenario is regression-oriented, so the main risk is subtle divergence between the script harness assertions and actual `cmd/go` behavior after loader, resolver, or build-graph changes

## Test/Build Signals
- The script issues 21 direct `go` command invocation(s), mixing success paths with expected failures to pin both normal behavior and diagnostics.
- Observed outputs are validated with `stdout`, `stderr`, `grep`, so the test is sensitive to exact text, regex shape, and file-content mutations.
- Inline fixtures make the script self-contained: 4 embedded file(s) are materialized before execution, so outcomes depend on the declared miniature package/module graph instead of ambient repository state.

# Research: sources/gcc/libgo/go/cmd/go/testdata/script/version_buildvcs_nested.txt

## Purpose
This script test exercises build-info VCS stamping and `go version -m` metadata inspection. Create a root module in a root Git repository. It acts as a regression fixture for `cmd/go`, encoding the command sequence and observable outcomes that should remain stable across future loader, module, workspace, vendor, build, or test-system changes.

## Important APIs/Data Structures
- The dominant command surface is `go mod`, `go build`; these are the `cmd/go` entry points whose behavior this script freezes.
- Important state is pushed through environment variables: `GOFLAGS`. Those knobs select module mode, workspace state, feature flags, or output locations.
- Key embedded data structures are the inline fixture files `main.go`.
- Feature guards such as `[!exec:git] skip`, `[!exec:hg] skip`, `[short] skip` define when the scenario is expected to run, avoiding false negatives on builders that intentionally lack the required capability.

## Control Flow
1. Create a root module in a root Git repository.
2. Nesting repositories in parent directories are ignored, as the current directory main package, and containing main module are in the same repository. This is an error in GOPATH mode (to prevent VCS injection), but for modules, we assume users have control over repositories they've checked out.
3. It's an error to build a package from a nested Git repository if the package is in a separate repository from the current directory or from the module root directory.
4. The run is closed out with `stderr` checks and `!`-prefixed expected failures, so most of the scenario’s value is in user-visible verification rather than setup alone.

## Dependencies
- The file is consumed by the `cmd/go` script test harness, so every line uses the txtar-like command language (`env`, `cd`, `stdout`, `stderr`, `cmpenv`, `grep`, `!` for expected failure, and fixture sections introduced by `-- path --`).
- Primary toolchain surface: `go mod`, `go build`.
- Scenario gating depends on environment knobs such as `GOFLAGS` and skip/feature guards such as `[!exec:git] skip`, `[!exec:hg] skip`, `[short] skip`.
- Non-`go` helpers used by the script include `env`, `mkdir`, `cd`, `exec`, `cp`, `stderr`, `rm`, so the test also depends on shell-visible filesystem or process behavior.
- The script embeds 1 fixture file(s): `main.go`. That includes 1 Go source file(s), 0 module/workspace file(s), and 0 additional asset or helper file(s).

## Integration Points
- This script anchors the `version_buildvcs_nested.txt` regression in the `build-info VCS stamping and `go version -m` metadata inspection` coverage area of `cmd/go`, so it serves as an executable behavioral contract rather than a reusable program module.
- Embedded Go sources provide the package graph, tests, fuzz targets, examples, or main packages that trigger the specific loader/build behavior under scrutiny.
- Because the assertions inspect command output and sometimes built binaries or generated files, the scenario integrates package loading with build, execution, or metadata inspection paths.

## Risks
- VCS stamping depends on repository discovery and external tools, so failures can either silently drop metadata or incorrectly hard-fail clean builds

## Test/Build Signals
- Execution is gated by `[!exec:git] skip`, `[!exec:hg] skip`, `[short] skip`, which documents the builder features required for the assertions to be valid.
- The script issues 11 direct `go` command invocation(s), mixing success paths with expected failures to pin both normal behavior and diagnostics.
- Observed outputs are validated with `stderr`, so the test is sensitive to exact text, regex shape, and file-content mutations.
- Inline fixtures make the script self-contained: 1 embedded file(s) are materialized before execution, so outcomes depend on the declared miniature package/module graph instead of ambient repository state.

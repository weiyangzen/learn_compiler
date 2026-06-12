# Research: sources/gcc/libgo/go/cmd/go/testdata/script/work_install_submodule.txt

## Purpose
This script test exercises workspace (`go work`) initialization, editing, environment, and package loading. This is a regression test for golang.org/issue/50036 Don't check sums for other modules in the workspace. It acts as a regression fixture for `cmd/go`, encoding the command sequence and observable outcomes that should remain stable across future loader, module, workspace, vendor, build, or test-system changes.

## Important APIs/Data Structures
- The dominant command surface is `go install`; these are the `cmd/go` entry points whose behavior this script freezes.
- Key embedded data structures are the inline fixture files `go.work`, `m/go.mod`, `m/m.go`, `m/sub/go.mod`, `m/sub/main.go`.

## Control Flow
1. This is a regression test for golang.org/issue/50036 Don't check sums for other modules in the workspace.

## Dependencies
- The file is consumed by the `cmd/go` script test harness, so every line uses the txtar-like command language (`env`, `cd`, `stdout`, `stderr`, `cmpenv`, `grep`, `!` for expected failure, and fixture sections introduced by `-- path --`).
- Primary toolchain surface: `go install`.
- Non-`go` helpers used by the script include `cd`, so the test also depends on shell-visible filesystem or process behavior.
- The script embeds 5 fixture file(s): `go.work`, `m/go.mod`, `m/m.go`, `m/sub/go.mod`, `m/sub/main.go`. That includes 2 Go source file(s), 3 module/workspace file(s), and 0 additional asset or helper file(s).

## Integration Points
- This script anchors the `work_install_submodule.txt` regression in the `workspace (`go work`) initialization, editing, environment, and package loading` coverage area of `cmd/go`, so it serves as an executable behavioral contract rather than a reusable program module.
- Embedded `go.mod` or `go.work` fixtures integrate directly with module/workspace loading, letting the script observe version selection, replacement, and metadata rewrite behavior.
- Embedded Go sources provide the package graph, tests, fuzz targets, examples, or main packages that trigger the specific loader/build behavior under scrutiny.
- Because the assertions inspect command output and sometimes built binaries or generated files, the scenario integrates package loading with build, execution, or metadata inspection paths.

## Risks
- Workspace resolution depends on relative paths, duplicate detection, and module selection; small ordering bugs can panic or select the wrong main modules

## Test/Build Signals
- The script issues 1 direct `go` command invocation(s), mixing success paths with expected failures to pin both normal behavior and diagnostics.
- Inline fixtures make the script self-contained: 5 embedded file(s) are materialized before execution, so outcomes depend on the declared miniature package/module graph instead of ambient repository state.

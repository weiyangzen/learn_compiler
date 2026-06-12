# Research: sources/gcc/libgo/go/cmd/go/testdata/script/work_module_not_in_go_work.txt

## Purpose
This script test exercises workspace (`go work`) initialization, editing, environment, and package loading. This is a regression test for issue #49632. The Go command should mention go.work if the user tries to load a local package that's in a module that's not in go.work and can't be resolved. It acts as a regression fixture for `cmd/go`, encoding the command sequence and observable outcomes that should remain stable across future loader, module, workspace, vendor, build, or test-system changes.

## Important APIs/Data Structures
- The dominant command surface is `go list`; these are the `cmd/go` entry points whose behavior this script freezes.
- Key embedded data structures are the inline fixture files `go.work`, `a/go.mod`, `a/a.go`, `b/go.mod`.

## Control Flow
1. This is a regression test for issue #49632. The Go command should mention go.work if the user tries to load a local package that's in a module that's not in go.work and can't be resolved.
2. The run is closed out with `stderr` checks and `!`-prefixed expected failures, so most of the scenario’s value is in user-visible verification rather than setup alone.

## Dependencies
- The file is consumed by the `cmd/go` script test harness, so every line uses the txtar-like command language (`env`, `cd`, `stdout`, `stderr`, `cmpenv`, `grep`, `!` for expected failure, and fixture sections introduced by `-- path --`).
- Primary toolchain surface: `go list`.
- Non-`go` helpers used by the script include `stderr`, so the test also depends on shell-visible filesystem or process behavior.
- The script embeds 4 fixture file(s): `go.work`, `a/go.mod`, `a/a.go`, `b/go.mod`. That includes 1 Go source file(s), 3 module/workspace file(s), and 0 additional asset or helper file(s).

## Integration Points
- This script anchors the `work_module_not_in_go_work.txt` regression in the `workspace (`go work`) initialization, editing, environment, and package loading` coverage area of `cmd/go`, so it serves as an executable behavioral contract rather than a reusable program module.
- Embedded `go.mod` or `go.work` fixtures integrate directly with module/workspace loading, letting the script observe version selection, replacement, and metadata rewrite behavior.
- Embedded Go sources provide the package graph, tests, fuzz targets, examples, or main packages that trigger the specific loader/build behavior under scrutiny.

## Risks
- Workspace resolution depends on relative paths, duplicate detection, and module selection; small ordering bugs can panic or select the wrong main modules

## Test/Build Signals
- The script issues 2 direct `go` command invocation(s), mixing success paths with expected failures to pin both normal behavior and diagnostics.
- Observed outputs are validated with `stderr`, so the test is sensitive to exact text, regex shape, and file-content mutations.
- Inline fixtures make the script self-contained: 4 embedded file(s) are materialized before execution, so outcomes depend on the declared miniature package/module graph instead of ambient repository state.

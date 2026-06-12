# Research: sources/gcc/libgo/go/cmd/go/testdata/script/work_init_path.txt

## Purpose
This script test exercises workspace (`go work`) initialization, editing, environment, and package loading. Regression test for https://go.dev/issue/51448. 'go work init . foo/bar' should produce a go.work file with the same paths as 'go work init; go work use -r .'. It acts as a regression fixture for `cmd/go`, encoding the command sequence and observable outcomes that should remain stable across future loader, module, workspace, vendor, build, or test-system changes.

## Important APIs/Data Structures
- The dominant command surface is `go work`; these are the `cmd/go` entry points whose behavior this script freezes.
- Key embedded data structures are the inline fixture files `go.mod`, `foo/bar/go.mod`.

## Control Flow
1. Regression test for https://go.dev/issue/51448. 'go work init . foo/bar' should produce a go.work file with the same paths as 'go work init; go work use -r .'.

## Dependencies
- The file is consumed by the `cmd/go` script test harness, so every line uses the txtar-like command language (`env`, `cd`, `stdout`, `stderr`, `cmpenv`, `grep`, `!` for expected failure, and fixture sections introduced by `-- path --`).
- Primary toolchain surface: `go work`.
- Non-`go` helpers used by the script include `mv`, `cmp`, so the test also depends on shell-visible filesystem or process behavior.
- The script embeds 2 fixture file(s): `go.mod`, `foo/bar/go.mod`. That includes 0 Go source file(s), 2 module/workspace file(s), and 0 additional asset or helper file(s).

## Integration Points
- This script anchors the `work_init_path.txt` regression in the `workspace (`go work`) initialization, editing, environment, and package loading` coverage area of `cmd/go`, so it serves as an executable behavioral contract rather than a reusable program module.
- Embedded `go.mod` or `go.work` fixtures integrate directly with module/workspace loading, letting the script observe version selection, replacement, and metadata rewrite behavior.

## Risks
- Workspace resolution depends on relative paths, duplicate detection, and module selection; small ordering bugs can panic or select the wrong main modules

## Test/Build Signals
- The script issues 3 direct `go` command invocation(s), mixing success paths with expected failures to pin both normal behavior and diagnostics.
- Inline fixtures make the script self-contained: 2 embedded file(s) are materialized before execution, so outcomes depend on the declared miniature package/module graph instead of ambient repository state.

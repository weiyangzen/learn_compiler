# Research: sources/gcc/libgo/go/cmd/go/testdata/script/work_edit.txt

## Purpose
This script test exercises workspace (`go work`) initialization, editing, environment, and package loading. Test editing go.work files. It acts as a regression fixture for `cmd/go`, encoding the command sequence and observable outcomes that should remain stable across future loader, module, workspace, vendor, build, or test-system changes.

## Important APIs/Data Structures
- The dominant command surface is `go work`; these are the `cmd/go` entry points whose behavior this script freezes.
- Important state is pushed through environment variables: `GOWORK`. Those knobs select module mode, workspace state, feature flags, or output locations.
- Key embedded data structures are the inline fixture files `m/go.mod`, `go.work.want_initial`, `go.work.want_use_n`, `go.work.want_go_118`, `go.work.want_dropuse_m`, `go.work.want_add_replaces`, `go.work.want_multiuse`, `go.work.want_multidropuse`, with additional fixtures extending the scenario.

## Control Flow
1. Test editing go.work files.
2. The run is closed out with `cmpenv` checks and `!`-prefixed expected failures, so most of the scenario’s value is in user-visible verification rather than setup alone.

## Dependencies
- The file is consumed by the `cmd/go` script test harness, so every line uses the txtar-like command language (`env`, `cd`, `stdout`, `stderr`, `cmpenv`, `grep`, `!` for expected failure, and fixture sections introduced by `-- path --`).
- Primary toolchain surface: `go work`.
- Scenario gating depends on environment knobs such as `GOWORK`.
- Non-`go` helpers used by the script include `cmpenv`, `cmp`, `env`, so the test also depends on shell-visible filesystem or process behavior.
- The script embeds 13 fixture file(s): `m/go.mod`, `go.work.want_initial`, `go.work.want_use_n`, `go.work.want_go_118`, `go.work.want_dropuse_m`, `go.work.want_add_replaces`, plus 7 more fixture file(s). That includes 0 Go source file(s), 1 module/workspace file(s), and 12 additional asset or helper file(s).

## Integration Points
- This script anchors the `work_edit.txt` regression in the `workspace (`go work`) initialization, editing, environment, and package loading` coverage area of `cmd/go`, so it serves as an executable behavioral contract rather than a reusable program module.
- Embedded `go.mod` or `go.work` fixtures integrate directly with module/workspace loading, letting the script observe version selection, replacement, and metadata rewrite behavior.

## Risks
- Workspace resolution depends on relative paths, duplicate detection, and module selection; small ordering bugs can panic or select the wrong main modules

## Test/Build Signals
- The script issues 11 direct `go` command invocation(s), mixing success paths with expected failures to pin both normal behavior and diagnostics.
- Observed outputs are validated with `cmpenv`, so the test is sensitive to exact text, regex shape, and file-content mutations.
- Inline fixtures make the script self-contained: 13 embedded file(s) are materialized before execution, so outcomes depend on the declared miniature package/module graph instead of ambient repository state.

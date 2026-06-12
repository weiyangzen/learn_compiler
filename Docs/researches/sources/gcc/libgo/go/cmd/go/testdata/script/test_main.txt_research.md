# Research: sources/gcc/libgo/go/cmd/go/testdata/script/test_main.txt

## Purpose
This script test exercises custom `TestMain` and generated test main integration. Test TestMain sees testing flags It acts as a regression fixture for `cmd/go`, encoding the command sequence and observable outcomes that should remain stable across future loader, module, workspace, vendor, build, or test-system changes.

## Important APIs/Data Structures
- The dominant command surface is `go test`; these are the `cmd/go` entry points whose behavior this script freezes.
- Key embedded data structures are the inline fixture files `standalone_main_normal_test.go`, `standalone_main_wrong_test.go`, `standalone_testmain_flag_test.go`, `standalone_testmain_not_call_os_exit_test.go`.

## Control Flow
1. Test TestMain sees testing flags
2. Test TestMain with wrong signature (Issue #22388)
3. Test TestMain does not call os.Exit (Issue #34129)
4. The run is closed out with `stdout`, `stderr` checks and `!`-prefixed expected failures, so most of the scenario’s value is in user-visible verification rather than setup alone.

## Dependencies
- The file is consumed by the `cmd/go` script test harness, so every line uses the txtar-like command language (`env`, `cd`, `stdout`, `stderr`, `cmpenv`, `grep`, `!` for expected failure, and fixture sections introduced by `-- path --`).
- Primary toolchain surface: `go test`.
- Non-`go` helpers used by the script include `stdout`, `stderr`, so the test also depends on shell-visible filesystem or process behavior.
- The script embeds 4 fixture file(s): `standalone_main_normal_test.go`, `standalone_main_wrong_test.go`, `standalone_testmain_flag_test.go`, `standalone_testmain_not_call_os_exit_test.go`. That includes 4 Go source file(s), 0 module/workspace file(s), and 0 additional asset or helper file(s).

## Integration Points
- This script anchors the `test_main.txt` regression in the `custom `TestMain` and generated test main integration` coverage area of `cmd/go`, so it serves as an executable behavioral contract rather than a reusable program module.
- Embedded Go sources provide the package graph, tests, fuzz targets, examples, or main packages that trigger the specific loader/build behavior under scrutiny.
- Because the assertions inspect command output and sometimes built binaries or generated files, the scenario integrates package loading with build, execution, or metadata inspection paths.

## Risks
- Test-runner regressions often surface as wrong exit codes, reordered output, cache misuse, or mismatches between package build failures and test result summaries

## Test/Build Signals
- The script issues 4 direct `go` command invocation(s), mixing success paths with expected failures to pin both normal behavior and diagnostics.
- Observed outputs are validated with `stdout`, `stderr`, so the test is sensitive to exact text, regex shape, and file-content mutations.
- Inline fixtures make the script self-contained: 4 embedded file(s) are materialized before execution, so outcomes depend on the declared miniature package/module graph instead of ambient repository state.

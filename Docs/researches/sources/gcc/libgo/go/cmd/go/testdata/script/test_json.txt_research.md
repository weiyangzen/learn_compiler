# Research: sources/gcc/libgo/go/cmd/go/testdata/script/test_json.txt

## Purpose
This script test exercises JSON event-stream formatting and failure/exit behavior for `go test -json`. Run go test -json on errors m/empty/pkg and m/skipper It would be nice to test that the output is interlaced but it seems to be impossible to do that in a short test that isn't also flaky. Just check that we get JSON output. It acts as a regression fixture for `cmd/go`, encoding the command sequence and observable outcomes that should remain stable across future loader, module, workspace, vendor, build, or test-system changes.

## Important APIs/Data Structures
- The dominant command surface is `go test`, `go tool`; these are the `cmd/go` entry points whose behavior this script freezes.
- Important state is pushed through environment variables: `GOCACHE`. Those knobs select module mode, workspace state, feature flags, or output locations.
- Key embedded data structures are the inline fixture files `go.mod`, `skipper/skip_test.go`, `empty/pkg/pkg.go`, `empty/pkgtest/pkg.go`, `empty/pkgtest/test_test.go`, `empty/pkgtestxtest/pkg.go`, `empty/pkgtestxtest/test_test.go`, `empty/pkgtestxtest/xtest_test.go`, with additional fixtures extending the scenario.
- Feature guards such as `[gccgo] skip # gccgo does not have standard packages`, `[short] skip` define when the scenario is expected to run, avoiding false negatives on builders that intentionally lack the required capability.

## Control Flow
1. Run go test -json on errors m/empty/pkg and m/skipper It would be nice to test that the output is interlaced but it seems to be impossible to do that in a short test that isn't also flaky. Just check that we get JSON output.
2. Check errors for run action
3. Check m/empty/pkg for output and skip actions
4. The run is closed out with `stdout` checks and `!`-prefixed expected failures, so most of the scenario’s value is in user-visible verification rather than setup alone.

## Dependencies
- The file is consumed by the `cmd/go` script test harness, so every line uses the txtar-like command language (`env`, `cd`, `stdout`, `stderr`, `cmpenv`, `grep`, `!` for expected failure, and fixture sections introduced by `-- path --`).
- Primary toolchain surface: `go test`, `go tool`.
- Scenario gating depends on environment knobs such as `GOCACHE` and skip/feature guards such as `[gccgo] skip # gccgo does not have standard packages`, `[short] skip`.
- Non-`go` helpers used by the script include `env`, `stdout`, so the test also depends on shell-visible filesystem or process behavior.
- The script embeds 14 fixture file(s): `go.mod`, `skipper/skip_test.go`, `empty/pkg/pkg.go`, `empty/pkgtest/pkg.go`, `empty/pkgtest/test_test.go`, `empty/pkgtestxtest/pkg.go`, plus 8 more fixture file(s). That includes 13 Go source file(s), 1 module/workspace file(s), and 0 additional asset or helper file(s).

## Integration Points
- This script anchors the `test_json.txt` regression in the `JSON event-stream formatting and failure/exit behavior for `go test -json`` coverage area of `cmd/go`, so it serves as an executable behavioral contract rather than a reusable program module.
- Embedded `go.mod` or `go.work` fixtures integrate directly with module/workspace loading, letting the script observe version selection, replacement, and metadata rewrite behavior.
- Embedded Go sources provide the package graph, tests, fuzz targets, examples, or main packages that trigger the specific loader/build behavior under scrutiny.
- Because the assertions inspect command output and sometimes built binaries or generated files, the scenario integrates package loading with build, execution, or metadata inspection paths.

## Risks
- Event-stream regressions can break downstream tooling that expects ordered `go test -json` actions and consistent terminal/exit signaling
- Test-runner regressions often surface as wrong exit codes, reordered output, cache misuse, or mismatches between package build failures and test result summaries

## Test/Build Signals
- Execution is gated by `[gccgo] skip # gccgo does not have standard packages`, `[short] skip`, which documents the builder features required for the assertions to be valid.
- The script issues 5 direct `go` command invocation(s), mixing success paths with expected failures to pin both normal behavior and diagnostics.
- Observed outputs are validated with `stdout`, so the test is sensitive to exact text, regex shape, and file-content mutations.
- Inline fixtures make the script self-contained: 14 embedded file(s) are materialized before execution, so outcomes depend on the declared miniature package/module graph instead of ambient repository state.

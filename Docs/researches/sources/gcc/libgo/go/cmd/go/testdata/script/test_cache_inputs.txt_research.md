# Research: sources/gcc/libgo/go/cmd/go/testdata/script/test_cache_inputs.txt

## Purpose
This script test exercises `go test` execution, filtering, caching, build failure, and reporting semantics. Test that cached test results are invalidated in response to changes to the external inputs to the test. It acts as a regression fixture for `cmd/go`, encoding the command sequence and observable outcomes that should remain stable across future loader, module, workspace, vendor, build, or test-system changes.

## Important APIs/Data Structures
- The dominant command surface is `go build`, `go test`; these are the `cmd/go` entry points whose behavior this script freezes.
- Important state is pushed through environment variables: `GO111MODULE`, `GOCACHE`, `TESTKEY`, `TEST_EXTERNAL_FILE`. Those knobs select module mode, workspace state, feature flags, or output locations.
- Key embedded data structures are the inline fixture files `testcache/file.txt`, `4x.txt`, `6x.txt`, `2y.txt`, `$WORK/external.txt`, `testcache/script.sh`, `testcache/testcache_test.go`, `mkold.go`.
- Feature guards such as `[short] skip`, `[GODEBUG:gocacheverify=1] skip`, `[!exec:/bin/sh] skip` define when the scenario is expected to run, avoiding false negatives on builders that intentionally lack the required capability.

## Control Flow
1. Test that cached test results are invalidated in response to changes to the external inputs to the test.
2. We're testing cache behavior, so start with a clean GOCACHE.
3. Build a helper binary to invoke os.Chtimes.
4. The run is closed out with `stdout` checks and `!`-prefixed expected failures, so most of the scenario’s value is in user-visible verification rather than setup alone.

## Dependencies
- The file is consumed by the `cmd/go` script test harness, so every line uses the txtar-like command language (`env`, `cd`, `stdout`, `stderr`, `cmpenv`, `grep`, `!` for expected failure, and fixture sections introduced by `-- path --`).
- Primary toolchain surface: `go build`, `go test`.
- Scenario gating depends on environment knobs such as `GO111MODULE`, `GOCACHE`, `TESTKEY`, `TEST_EXTERNAL_FILE` and skip/feature guards such as `[short] skip`, `[GODEBUG:gocacheverify=1] skip`, `[!exec:/bin/sh] skip`.
- Non-`go` helpers used by the script include `env`, `exec`, `stdout`, `cp`, `rm`, `chmod`, so the test also depends on shell-visible filesystem or process behavior.
- The script embeds 8 fixture file(s): `testcache/file.txt`, `4x.txt`, `6x.txt`, `2y.txt`, `$WORK/external.txt`, `testcache/script.sh`, plus 2 more fixture file(s). That includes 2 Go source file(s), 0 module/workspace file(s), and 6 additional asset or helper file(s).

## Integration Points
- This script anchors the `test_cache_inputs.txt` regression in the ``go test` execution, filtering, caching, build failure, and reporting semantics` coverage area of `cmd/go`, so it serves as an executable behavioral contract rather than a reusable program module.
- Embedded Go sources provide the package graph, tests, fuzz targets, examples, or main packages that trigger the specific loader/build behavior under scrutiny.
- Because the assertions inspect command output and sometimes built binaries or generated files, the scenario integrates package loading with build, execution, or metadata inspection paths.

## Risks
- Test-runner regressions often surface as wrong exit codes, reordered output, cache misuse, or mismatches between package build failures and test result summaries

## Test/Build Signals
- Execution is gated by `[short] skip`, `[GODEBUG:gocacheverify=1] skip`, `[!exec:/bin/sh] skip`, which documents the builder features required for the assertions to be valid.
- The script issues 38 direct `go` command invocation(s), mixing success paths with expected failures to pin both normal behavior and diagnostics.
- Observed outputs are validated with `stdout`, so the test is sensitive to exact text, regex shape, and file-content mutations.
- Inline fixtures make the script self-contained: 8 embedded file(s) are materialized before execution, so outcomes depend on the declared miniature package/module graph instead of ambient repository state.

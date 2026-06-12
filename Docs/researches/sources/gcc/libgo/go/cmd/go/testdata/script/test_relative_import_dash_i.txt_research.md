# Research: sources/gcc/libgo/go/cmd/go/testdata/script/test_relative_import_dash_i.txt

## Purpose
This script test exercises `go test` execution, filtering, caching, build failure, and reporting semantics. Relative imports in go test -i It acts as a regression fixture for `cmd/go`, encoding the command sequence and observable outcomes that should remain stable across future loader, module, workspace, vendor, build, or test-system changes.

## Important APIs/Data Structures
- The dominant command surface is `go test`; these are the `cmd/go` entry points whose behavior this script freezes.
- Important state is pushed through environment variables: `GO111MODULE`, `GOPATH`. Those knobs select module mode, workspace state, feature flags, or output locations.
- Key embedded data structures are the inline fixture files `testimport/p.go`, `testimport/p1/p1.go`, `testimport/p_test.go`.

## Control Flow
1. Relative imports in go test -i
2. Run tests outside GOPATH.
3. Check that it's safe to pass -i (which installs dependencies in $GOPATH/pkg) to go test.

## Dependencies
- The file is consumed by the `cmd/go` script test harness, so every line uses the txtar-like command language (`env`, `cd`, `stdout`, `stderr`, `cmpenv`, `grep`, `!` for expected failure, and fixture sections introduced by `-- path --`).
- Primary toolchain surface: `go test`.
- Scenario gating depends on environment knobs such as `GO111MODULE`, `GOPATH`.
- Non-`go` helpers used by the script include `env`, `stale`, so the test also depends on shell-visible filesystem or process behavior.
- The script embeds 3 fixture file(s): `testimport/p.go`, `testimport/p1/p1.go`, `testimport/p_test.go`. That includes 3 Go source file(s), 0 module/workspace file(s), and 0 additional asset or helper file(s).

## Integration Points
- This script anchors the `test_relative_import_dash_i.txt` regression in the ``go test` execution, filtering, caching, build failure, and reporting semantics` coverage area of `cmd/go`, so it serves as an executable behavioral contract rather than a reusable program module.
- Embedded Go sources provide the package graph, tests, fuzz targets, examples, or main packages that trigger the specific loader/build behavior under scrutiny.
- Because the assertions inspect command output and sometimes built binaries or generated files, the scenario integrates package loading with build, execution, or metadata inspection paths.

## Risks
- Test-runner regressions often surface as wrong exit codes, reordered output, cache misuse, or mismatches between package build failures and test result summaries

## Test/Build Signals
- The script issues 1 direct `go` command invocation(s), mixing success paths with expected failures to pin both normal behavior and diagnostics.
- Inline fixtures make the script self-contained: 3 embedded file(s) are materialized before execution, so outcomes depend on the declared miniature package/module graph instead of ambient repository state.

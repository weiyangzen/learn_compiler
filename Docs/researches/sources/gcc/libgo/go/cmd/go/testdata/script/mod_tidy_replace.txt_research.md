# Research: sources/gcc/libgo/go/cmd/go/testdata/script/mod_tidy_replace.txt

## Purpose
This script test exercises `go mod tidy` module-graph and requirement maintenance. golang.org/issue/30166: 'go mod tidy' should not crash if a replaced module is involved in a cycle. It acts as a regression fixture for `cmd/go`, encoding the command sequence and observable outcomes that should remain stable across future loader, module, workspace, vendor, build, or test-system changes.

## Important APIs/Data Structures
- The dominant command surface is `go mod`, `go list`, `go get`; these are the `cmd/go` entry points whose behavior this script freezes.
- Important state is pushed through environment variables: `GO111MODULE`, `GOFLAGS`, `GOTRACEBACK`. Those knobs select module mode, workspace state, feature flags, or output locations.
- Key embedded data structures are the inline fixture files `go.mod`, `imports.go`, `outside/go.mod`, `not-rsc.io/quote/v3/go.mod`, `not-rsc.io/quote/v3/quote.go`, `cycle/go.mod`, `cycle/cycle.go`, `cycle/a/a.go`, with additional fixtures extending the scenario.
- Feature guards such as `[short] skip` define when the scenario is expected to run, avoiding false negatives on builders that intentionally lack the required capability.

## Control Flow
1. golang.org/issue/30166: 'go mod tidy' should not crash if a replaced module is involved in a cycle.
2. From inside the module, 'go list -m all' should NOT include transitive requirements of modules that have been replaced.
3. From outside the module, 'go list -m all' should include them.
4. The run is closed out with `stdout`, `stderr`, `grep` checks and `!`-prefixed expected failures, so most of the scenario’s value is in user-visible verification rather than setup alone.

## Dependencies
- The file is consumed by the `cmd/go` script test harness, so every line uses the txtar-like command language (`env`, `cd`, `stdout`, `stderr`, `cmpenv`, `grep`, `!` for expected failure, and fixture sections introduced by `-- path --`).
- Primary toolchain surface: `go mod`, `go list`, `go get`.
- Scenario gating depends on environment knobs such as `GO111MODULE`, `GOFLAGS`, `GOTRACEBACK` and skip/feature guards such as `[short] skip`.
- Non-`go` helpers used by the script include `env`, `cd`, `stdout`, `grep`, `stderr`, so the test also depends on shell-visible filesystem or process behavior.
- The script embeds 14 fixture file(s): `go.mod`, `imports.go`, `outside/go.mod`, `not-rsc.io/quote/v3/go.mod`, `not-rsc.io/quote/v3/quote.go`, `cycle/go.mod`, plus 8 more fixture file(s). That includes 7 Go source file(s), 7 module/workspace file(s), and 0 additional asset or helper file(s).

## Integration Points
- This script anchors the `mod_tidy_replace.txt` regression in the ``go mod tidy` module-graph and requirement maintenance` coverage area of `cmd/go`, so it serves as an executable behavioral contract rather than a reusable program module.
- Embedded `go.mod` or `go.work` fixtures integrate directly with module/workspace loading, letting the script observe version selection, replacement, and metadata rewrite behavior.
- Embedded Go sources provide the package graph, tests, fuzz targets, examples, or main packages that trigger the specific loader/build behavior under scrutiny.

## Risks
- Replacement edges can diverge from the original module graph, so regressions usually show up as missing indirect requirements, inconsistent `go list -m all` output, or duplicate-path conflicts
- Tidy regressions usually manifest as unstable `go.mod`/`go.sum` edits, version backslides, or package loading loops

## Test/Build Signals
- Execution is gated by `[short] skip`, which documents the builder features required for the assertions to be valid.
- The script issues 9 direct `go` command invocation(s), mixing success paths with expected failures to pin both normal behavior and diagnostics.
- Observed outputs are validated with `stdout`, `stderr`, `grep`, so the test is sensitive to exact text, regex shape, and file-content mutations.
- Inline fixtures make the script self-contained: 14 embedded file(s) are materialized before execution, so outcomes depend on the declared miniature package/module graph instead of ambient repository state.

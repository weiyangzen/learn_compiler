# Research: sources/gcc/libgo/go/cmd/go/testdata/script/mod_tidy_version.txt

## Purpose
This script test exercises `go mod tidy` module-graph and requirement maintenance. https://golang.org/issue/45094: 'go mod tidy' now accepts a '-go' flag to change the language version in use. The package import graph used in this test looks like: m --- a --- b | b_test --- c | c_test --- d The module diagram looks like: m --- a --- b | + --- c | + --- d Module b omits its dependency on c, and module c omits its dependency on d. In go 1.15, the tidy main module must require a (because it is direct), c (because it is a missing test dependency of an imported package), and d (because it is a missing transitive test dependency). In go 1.16, the tidy main module can omit d because it is no longer included in "all". In go 1.17, the main module must explicitly require b (because it is transitively imported by the main module). It acts as a regression fixture for `cmd/go`, encoding the command sequence and observable outcomes that should remain stable across future loader, module, workspace, vendor, build, or test-system changes.

## Important APIs/Data Structures
- The dominant command surface is `go mod`; these are the `cmd/go` entry points whose behavior this script freezes.
- Key embedded data structures are the inline fixture files `go.mod`, `m.go`, `go.mod.115`, `go.mod.115-2`, `go.mod.116`, `go.mod.117`, `go.mod.latest`, `a/go.mod`, with additional fixtures extending the scenario.

## Control Flow
1. https://golang.org/issue/45094: 'go mod tidy' now accepts a '-go' flag to change the language version in use. The package import graph used in this test looks like: m --- a --- b | b_test --- c | c_test --- d The module diagram looks like: m --- a --- b | + --- c | + --- d Module b omits its dependency on c, and module c omits its dependency on d. In go 1.15, the tidy main module must require a (because it is direct), c (because it is a missing test dependency of an imported package), and d (because it is a missing transitive test dependency). In go 1.16, the tidy main module can omit d because it is no longer included in "all". In go 1.17, the main module must explicitly require b (because it is transitively imported by the main module).
2. An invalid argument should be rejected.
3. Supported versions should change the go.mod file to be tidy according to the indicated version.
4. The run is closed out with `stderr`, `cmpenv` checks and `!`-prefixed expected failures, so most of the scenario’s value is in user-visible verification rather than setup alone.

## Dependencies
- The file is consumed by the `cmd/go` script test harness, so every line uses the txtar-like command language (`env`, `cd`, `stdout`, `stderr`, `cmpenv`, `grep`, `!` for expected failure, and fixture sections introduced by `-- path --`).
- Primary toolchain surface: `go mod`.
- Non-`go` helpers used by the script include `cp`, `stderr`, `cmp`, `cmpenv`, so the test also depends on shell-visible filesystem or process behavior.
- The script embeds 17 fixture file(s): `go.mod`, `m.go`, `go.mod.115`, `go.mod.115-2`, `go.mod.116`, `go.mod.117`, plus 11 more fixture file(s). That includes 7 Go source file(s), 5 module/workspace file(s), and 5 additional asset or helper file(s).

## Integration Points
- This script anchors the `mod_tidy_version.txt` regression in the ``go mod tidy` module-graph and requirement maintenance` coverage area of `cmd/go`, so it serves as an executable behavioral contract rather than a reusable program module.
- Embedded `go.mod` or `go.work` fixtures integrate directly with module/workspace loading, letting the script observe version selection, replacement, and metadata rewrite behavior.
- Embedded Go sources provide the package graph, tests, fuzz targets, examples, or main packages that trigger the specific loader/build behavior under scrutiny.

## Risks
- Tidy regressions usually manifest as unstable `go.mod`/`go.sum` edits, version backslides, or package loading loops

## Test/Build Signals
- The script issues 12 direct `go` command invocation(s), mixing success paths with expected failures to pin both normal behavior and diagnostics.
- Observed outputs are validated with `stderr`, `cmpenv`, so the test is sensitive to exact text, regex shape, and file-content mutations.
- Inline fixtures make the script self-contained: 17 embedded file(s) are materialized before execution, so outcomes depend on the declared miniature package/module graph instead of ambient repository state.

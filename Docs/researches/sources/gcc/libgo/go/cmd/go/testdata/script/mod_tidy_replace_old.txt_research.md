# Research: sources/gcc/libgo/go/cmd/go/testdata/script/mod_tidy_replace_old.txt

## Purpose
This script test exercises `go mod tidy` module-graph and requirement maintenance. Regression test for https://golang.org/issue/46659. If a 'replace' directive specifies an older-than-selected version of a module, 'go mod tidy' shouldn't try to add that version to the build list to resolve a missing package: it won't be selected, and would cause the module loader to loop indefinitely trying to resolve the package. It acts as a regression fixture for `cmd/go`, encoding the command sequence and observable outcomes that should remain stable across future loader, module, workspace, vendor, build, or test-system changes.

## Important APIs/Data Structures
- The dominant command surface is `go mod`; these are the `cmd/go` entry points whose behavior this script freezes.
- Key embedded data structures are the inline fixture files `go.mod`, `m.go`.

## Control Flow
1. Regression test for https://golang.org/issue/46659. If a 'replace' directive specifies an older-than-selected version of a module, 'go mod tidy' shouldn't try to add that version to the build list to resolve a missing package: it won't be selected, and would cause the module loader to loop indefinitely trying to resolve the package.
2. The run is closed out with `stderr` checks and `!`-prefixed expected failures, so most of the scenario’s value is in user-visible verification rather than setup alone.

## Dependencies
- The file is consumed by the `cmd/go` script test harness, so every line uses the txtar-like command language (`env`, `cd`, `stdout`, `stderr`, `cmpenv`, `grep`, `!` for expected failure, and fixture sections introduced by `-- path --`).
- Primary toolchain surface: `go mod`.
- Non-`go` helpers used by the script include `cp`, `stderr`, `cmp`, so the test also depends on shell-visible filesystem or process behavior.
- The script embeds 2 fixture file(s): `go.mod`, `m.go`. That includes 1 Go source file(s), 1 module/workspace file(s), and 0 additional asset or helper file(s).

## Integration Points
- This script anchors the `mod_tidy_replace_old.txt` regression in the ``go mod tidy` module-graph and requirement maintenance` coverage area of `cmd/go`, so it serves as an executable behavioral contract rather than a reusable program module.
- Embedded `go.mod` or `go.work` fixtures integrate directly with module/workspace loading, letting the script observe version selection, replacement, and metadata rewrite behavior.
- Embedded Go sources provide the package graph, tests, fuzz targets, examples, or main packages that trigger the specific loader/build behavior under scrutiny.

## Risks
- Replacement edges can diverge from the original module graph, so regressions usually show up as missing indirect requirements, inconsistent `go list -m all` output, or duplicate-path conflicts
- Tidy regressions usually manifest as unstable `go.mod`/`go.sum` edits, version backslides, or package loading loops

## Test/Build Signals
- The script issues 2 direct `go` command invocation(s), mixing success paths with expected failures to pin both normal behavior and diagnostics.
- Observed outputs are validated with `stderr`, so the test is sensitive to exact text, regex shape, and file-content mutations.
- Inline fixtures make the script self-contained: 2 embedded file(s) are materialized before execution, so outcomes depend on the declared miniature package/module graph instead of ambient repository state.

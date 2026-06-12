# Research: sources/gcc/libgo/go/cmd/go/testdata/script/mod_vendor_goversion.txt

## Purpose
This script test exercises module vendoring, `vendor/modules.txt`, and vendor-mode package resolution. https://golang.org/issue/36876: As of Go 1.17, vendor/modules.txt should indicate the language version used by each dependency. It acts as a regression fixture for `cmd/go`, encoding the command sequence and observable outcomes that should remain stable across future loader, module, workspace, vendor, build, or test-system changes.

## Important APIs/Data Structures
- The dominant command surface is `go build`, `go mod`; these are the `cmd/go` entry points whose behavior this script freezes.
- Key embedded data structures are the inline fixture files `go.mod`, `m.go`, `bad114/go.mod`, `bad114/bad114.go`, `need117/go.mod`, `need117/need117.go`.
- Feature guards such as `[short] skip` define when the scenario is expected to run, avoiding false negatives on builders that intentionally lack the required capability.

## Control Flow
1. https://golang.org/issue/36876: As of Go 1.17, vendor/modules.txt should indicate the language version used by each dependency.
2. Control case: without a vendor directory, need117 builds and bad114 doesn't.
3. With a vendor/modules.txt lacking language versions, the world is topsy-turvy, because we have to guess a uniform version for everything. We always guess Go 1.16, because that was the last version for which 'go mod vendor' failed to record dependency versions, and it has most of the language features added since modules were introduced in Go 1.11. Even so, modules that declare 'go 1.17' and use 1.17 features spuriously fail to build, and modules that declare an older version and use features from a newer one spuriously build (instead of failing as they ought to).
4. The run is closed out with `stderr`, `grep` checks and `!`-prefixed expected failures, so most of the scenario’s value is in user-visible verification rather than setup alone.

## Dependencies
- The file is consumed by the `cmd/go` script test harness, so every line uses the txtar-like command language (`env`, `cd`, `stdout`, `stderr`, `cmpenv`, `grep`, `!` for expected failure, and fixture sections introduced by `-- path --`).
- Primary toolchain surface: `go build`, `go mod`.
- Scenario gating depends on skip/feature guards such as `[short] skip`.
- Non-`go` helpers used by the script include `stderr`, `grep`, so the test also depends on shell-visible filesystem or process behavior.
- The script embeds 6 fixture file(s): `go.mod`, `m.go`, `bad114/go.mod`, `bad114/bad114.go`, `need117/go.mod`, `need117/need117.go`. That includes 3 Go source file(s), 3 module/workspace file(s), and 0 additional asset or helper file(s).

## Integration Points
- This script anchors the `mod_vendor_goversion.txt` regression in the `module vendoring, `vendor/modules.txt`, and vendor-mode package resolution` coverage area of `cmd/go`, so it serves as an executable behavioral contract rather than a reusable program module.
- Embedded `go.mod` or `go.work` fixtures integrate directly with module/workspace loading, letting the script observe version selection, replacement, and metadata rewrite behavior.
- Embedded Go sources provide the package graph, tests, fuzz targets, examples, or main packages that trigger the specific loader/build behavior under scrutiny.
- Because the assertions inspect command output and sometimes built binaries or generated files, the scenario integrates package loading with build, execution, or metadata inspection paths.

## Risks
- Vendor manifest drift (`vendor/modules.txt`) can desynchronize package resolution, pruning, and reproducibility between module mode and vendor mode

## Test/Build Signals
- Execution is gated by `[short] skip`, which documents the builder features required for the assertions to be valid.
- The script issues 9 direct `go` command invocation(s), mixing success paths with expected failures to pin both normal behavior and diagnostics.
- Observed outputs are validated with `stderr`, `grep`, so the test is sensitive to exact text, regex shape, and file-content mutations.
- Inline fixtures make the script self-contained: 6 embedded file(s) are materialized before execution, so outcomes depend on the declared miniature package/module graph instead of ambient repository state.

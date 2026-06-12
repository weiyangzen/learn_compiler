# Research: sources/gcc/libgo/go/cmd/go/testdata/script/version_buildvcs_git.txt

## Purpose
This script test exercises build-info VCS stamping and `go version -m` metadata inspection. This test checks that VCS information is stamped into Go binaries by default, controlled with -buildvcs. This test focuses on Git. Other tests focus on other VCS tools but may not cover common functionality. It acts as a regression fixture for `cmd/go`, encoding the command sequence and observable outcomes that should remain stable across future loader, module, workspace, vendor, build, or test-system changes.

## Important APIs/Data Structures
- The dominant command surface is `go install`, `go version`, `go list`, `go mod`; these are the `cmd/go` entry points whose behavior this script freezes.
- Important state is pushed through environment variables: `GOBIN`, `oldpath`, `PATH`. Those knobs select module mode, workspace state, feature flags, or output locations.
- Key embedded data structures are the inline fixture files `$WORK/fakebin/git`, `$WORK/fakebin/git.bat`, `repo/README`, `repo/a/go.mod`, `repo/a/a.go`, `repo/a/library/f.go`, `repo/a/othermain/f.go`, `repo/b/go.mod`, with additional fixtures extending the scenario.
- Feature guards such as `[!exec:git] skip`, `[short] skip` define when the scenario is expected to run, avoiding false negatives on builders that intentionally lack the required capability.

## Control Flow
1. This test checks that VCS information is stamped into Go binaries by default, controlled with -buildvcs. This test focuses on Git. Other tests focus on other VCS tools but may not cover common functionality.
2. If there's no local repository, there's no VCS info.
3. If there is a repository, but it can't be used for some reason, there should be an error. It should hint about -buildvcs=false. Also ensure that multiple errors are collected by "go list -e".
4. The run is closed out with `stdout`, `stderr` checks and `!`-prefixed expected failures, so most of the scenario’s value is in user-visible verification rather than setup alone.

## Dependencies
- The file is consumed by the `cmd/go` script test harness, so every line uses the txtar-like command language (`env`, `cd`, `stdout`, `stderr`, `cmpenv`, `grep`, `!` for expected failure, and fixture sections introduced by `-- path --`).
- Primary toolchain surface: `go install`, `go version`, `go list`, `go mod`.
- Scenario gating depends on environment knobs such as `GOBIN`, `oldpath`, `PATH` and skip/feature guards such as `[!exec:git] skip`, `[short] skip`.
- Non-`go` helpers used by the script include `env`, `cd`, `stdout`, `rm`, `mkdir`, `chmod`, `exec`, `stderr`, so the test also depends on shell-visible filesystem or process behavior.
- The script embeds 14 fixture file(s): `$WORK/fakebin/git`, `$WORK/fakebin/git.bat`, `repo/README`, `repo/a/go.mod`, `repo/a/a.go`, `repo/a/library/f.go`, plus 8 more fixture file(s). That includes 6 Go source file(s), 4 module/workspace file(s), and 4 additional asset or helper file(s).

## Integration Points
- This script anchors the `version_buildvcs_git.txt` regression in the `build-info VCS stamping and `go version -m` metadata inspection` coverage area of `cmd/go`, so it serves as an executable behavioral contract rather than a reusable program module.
- Embedded `go.mod` or `go.work` fixtures integrate directly with module/workspace loading, letting the script observe version selection, replacement, and metadata rewrite behavior.
- Embedded Go sources provide the package graph, tests, fuzz targets, examples, or main packages that trigger the specific loader/build behavior under scrutiny.
- Because the assertions inspect command output and sometimes built binaries or generated files, the scenario integrates package loading with build, execution, or metadata inspection paths.

## Risks
- VCS stamping depends on repository discovery and external tools, so failures can either silently drop metadata or incorrectly hard-fail clean builds

## Test/Build Signals
- Execution is gated by `[!exec:git] skip`, `[short] skip`, which documents the builder features required for the assertions to be valid.
- The script issues 27 direct `go` command invocation(s), mixing success paths with expected failures to pin both normal behavior and diagnostics.
- Observed outputs are validated with `stdout`, `stderr`, so the test is sensitive to exact text, regex shape, and file-content mutations.
- Inline fixtures make the script self-contained: 14 embedded file(s) are materialized before execution, so outcomes depend on the declared miniature package/module graph instead of ambient repository state.

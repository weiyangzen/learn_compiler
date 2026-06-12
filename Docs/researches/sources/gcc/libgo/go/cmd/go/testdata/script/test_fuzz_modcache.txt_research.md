# Research: sources/gcc/libgo/go/cmd/go/testdata/script/test_fuzz_modcache.txt

## Purpose
This script test exercises fuzzing execution, corpus handling, caching, minimization, and failure semantics in `go test`. This test demonstrates the fuzz corpus behavior for packages outside of the main module. (See https://golang.org/issue/48495.) It acts as a regression fixture for `cmd/go`, encoding the command sequence and observable outcomes that should remain stable across future loader, module, workspace, vendor, build, or test-system changes.

## Important APIs/Data Structures
- The dominant command surface is `go get`, `go test`, `go mod`; these are the `cmd/go` entry points whose behavior this script freezes.
- Important state is pushed through environment variables: `GOFLAGS`. Those knobs select module mode, workspace state, feature flags, or output locations.
- Key embedded data structures are the inline fixture files `go.mod`.
- Feature guards such as `[short] skip` define when the scenario is expected to run, avoiding false negatives on builders that intentionally lack the required capability.

## Control Flow
1. This test demonstrates the fuzz corpus behavior for packages outside of the main module. (See https://golang.org/issue/48495.)
2. Set -modcacherw so that the test behaves the same regardless of whether the module cache is writable. (For example, on some platforms it can always be written if the user is running as root.) At one point, a failing fuzz test in a writable module cache would corrupt module checksums in the cache.
3. When the upstream module has no test corpus, running 'go test' should succeed, but 'go test -fuzz=.' should error out before running the test. (It should NOT corrupt the module cache by writing out new fuzz inputs, even if the cache is writable.)
4. The run is closed out with `stdout`, `stderr` checks and `!`-prefixed expected failures, so most of the scenario’s value is in user-visible verification rather than setup alone.

## Dependencies
- The file is consumed by the `cmd/go` script test harness, so every line uses the txtar-like command language (`env`, `cd`, `stdout`, `stderr`, `cmpenv`, `grep`, `!` for expected failure, and fixture sections introduced by `-- path --`).
- Primary toolchain surface: `go get`, `go test`, `go mod`.
- Scenario gating depends on environment knobs such as `GOFLAGS` and skip/feature guards such as `[short] skip`.
- Non-`go` helpers used by the script include `env`, `stdout`, `stderr`, so the test also depends on shell-visible filesystem or process behavior.
- The script embeds 1 fixture file(s): `go.mod`. That includes 0 Go source file(s), 1 module/workspace file(s), and 0 additional asset or helper file(s).

## Integration Points
- This script anchors the `test_fuzz_modcache.txt` regression in the `fuzzing execution, corpus handling, caching, minimization, and failure semantics in `go test`` coverage area of `cmd/go`, so it serves as an executable behavioral contract rather than a reusable program module.
- Embedded `go.mod` or `go.work` fixtures integrate directly with module/workspace loading, letting the script observe version selection, replacement, and metadata rewrite behavior.
- Because the assertions inspect command output and sometimes built binaries or generated files, the scenario integrates package loading with build, execution, or metadata inspection paths.

## Risks
- Fuzzing regressions often surface as incorrect exit codes, corpus decoding mistakes, cache poisoning, or missed minimization/cleanup behavior

## Test/Build Signals
- Execution is gated by `[short] skip`, which documents the builder features required for the assertions to be valid.
- The script issues 10 direct `go` command invocation(s), mixing success paths with expected failures to pin both normal behavior and diagnostics.
- Observed outputs are validated with `stdout`, `stderr`, so the test is sensitive to exact text, regex shape, and file-content mutations.
- Inline fixtures make the script self-contained: 1 embedded file(s) are materialized before execution, so outcomes depend on the declared miniature package/module graph instead of ambient repository state.

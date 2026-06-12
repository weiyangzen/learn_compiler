# Research: sources/gcc/libgo/go/cmd/go/testdata/script/vendor_complex.txt

## Purpose
This script test exercises GOPATH vendoring import resolution and vendor tree precedence. smoke test for complex build configuration It acts as a regression fixture for `cmd/go`, encoding the command sequence and observable outcomes that should remain stable across future loader, module, workspace, vendor, build, or test-system changes.

## Important APIs/Data Structures
- The dominant command surface is `go build`; these are the `cmd/go` entry points whose behavior this script freezes.
- Important state is pushed through environment variables: `GO111MODULE`. Those knobs select module mode, workspace state, feature flags, or output locations.
- Key embedded data structures are the inline fixture files `complex/main.go`, `complex/nest/sub/test12/p.go`, `complex/nest/sub/test23/p.go`, `complex/nest/sub/vendor/v2/v2.go`, `complex/nest/vendor/v1/v1.go`, `complex/nest/vendor/v2/v2.go`, `complex/nest/vendor/v3/v3.go`, `complex/vendor/v/v.go`, with additional fixtures extending the scenario.
- Feature guards such as `[exec:gccgo] go build -compiler=gccgo -o complex.exe complex` define when the scenario is expected to run, avoiding false negatives on builders that intentionally lack the required capability.

## Control Flow
1. smoke test for complex build configuration

## Dependencies
- The file is consumed by the `cmd/go` script test harness, so every line uses the txtar-like command language (`env`, `cd`, `stdout`, `stderr`, `cmpenv`, `grep`, `!` for expected failure, and fixture sections introduced by `-- path --`).
- Primary toolchain surface: `go build`.
- Scenario gating depends on environment knobs such as `GO111MODULE` and skip/feature guards such as `[exec:gccgo] go build -compiler=gccgo -o complex.exe complex`.
- Non-`go` helpers used by the script include `env`, so the test also depends on shell-visible filesystem or process behavior.
- The script embeds 9 fixture file(s): `complex/main.go`, `complex/nest/sub/test12/p.go`, `complex/nest/sub/test23/p.go`, `complex/nest/sub/vendor/v2/v2.go`, `complex/nest/vendor/v1/v1.go`, `complex/nest/vendor/v2/v2.go`, plus 3 more fixture file(s). That includes 9 Go source file(s), 0 module/workspace file(s), and 0 additional asset or helper file(s).

## Integration Points
- This script anchors the `vendor_complex.txt` regression in the `GOPATH vendoring import resolution and vendor tree precedence` coverage area of `cmd/go`, so it serves as an executable behavioral contract rather than a reusable program module.
- Vendored fixture paths connect the scenario to vendor-mode import resolution and `vendor/modules.txt` maintenance.
- Embedded Go sources provide the package graph, tests, fuzz targets, examples, or main packages that trigger the specific loader/build behavior under scrutiny.
- Because the assertions inspect command output and sometimes built binaries or generated files, the scenario integrates package loading with build, execution, or metadata inspection paths.

## Risks
- Vendor manifest drift (`vendor/modules.txt`) can desynchronize package resolution, pruning, and reproducibility between module mode and vendor mode

## Test/Build Signals
- Execution is gated by `[exec:gccgo] go build -compiler=gccgo -o complex.exe complex`, which documents the builder features required for the assertions to be valid.
- The script issues 1 direct `go` command invocation(s), mixing success paths with expected failures to pin both normal behavior and diagnostics.
- Inline fixtures make the script self-contained: 9 embedded file(s) are materialized before execution, so outcomes depend on the declared miniature package/module graph instead of ambient repository state.

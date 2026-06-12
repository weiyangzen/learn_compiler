# Research: sources/gcc/libgo/go/cmd/go/testdata/script/vendor_test_issue11864.txt

## Purpose
This script test exercises GOPATH vendoring import resolution and vendor tree precedence. test -i should work like build -i (golang.org/issue/11988) It acts as a regression fixture for `cmd/go`, encoding the command sequence and observable outcomes that should remain stable across future loader, module, workspace, vendor, build, or test-system changes.

## Important APIs/Data Structures
- The dominant command surface is `go get`, `go build`, `go test`; these are the `cmd/go` entry points whose behavior this script freezes.
- Important state is pushed through environment variables: `GO111MODULE`. Those knobs select module mode, workspace state, feature flags, or output locations.
- This file does not embed fixtures, so the important state lives in script-harness commands, the working directory, and repository-side testdata referenced by the scenario.
- Feature guards such as `[!net] skip`, `[!exec:git] skip` define when the scenario is expected to run, avoiding false negatives on builders that intentionally lack the required capability.

## Control Flow
1. build -i should work
2. test -i should work like build -i (golang.org/issue/11988)
3. test should work too

## Dependencies
- The file is consumed by the `cmd/go` script test harness, so every line uses the txtar-like command language (`env`, `cd`, `stdout`, `stderr`, `cmpenv`, `grep`, `!` for expected failure, and fixture sections introduced by `-- path --`).
- Primary toolchain surface: `go get`, `go build`, `go test`.
- Scenario gating depends on environment knobs such as `GO111MODULE` and skip/feature guards such as `[!net] skip`, `[!exec:git] skip`.
- Non-`go` helpers used by the script include `env`, so the test also depends on shell-visible filesystem or process behavior.

## Integration Points
- This script anchors the `vendor_test_issue11864.txt` regression in the `GOPATH vendoring import resolution and vendor tree precedence` coverage area of `cmd/go`, so it serves as an executable behavioral contract rather than a reusable program module.
- Because the assertions inspect command output and sometimes built binaries or generated files, the scenario integrates package loading with build, execution, or metadata inspection paths.

## Risks
- Vendor manifest drift (`vendor/modules.txt`) can desynchronize package resolution, pruning, and reproducibility between module mode and vendor mode

## Test/Build Signals
- Execution is gated by `[!net] skip`, `[!exec:git] skip`, which documents the builder features required for the assertions to be valid.
- The script issues 8 direct `go` command invocation(s), mixing success paths with expected failures to pin both normal behavior and diagnostics.

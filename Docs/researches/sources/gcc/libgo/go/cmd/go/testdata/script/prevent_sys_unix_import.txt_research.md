# Research: sources/gcc/libgo/go/cmd/go/testdata/script/prevent_sys_unix_import.txt

## Purpose
This script test exercises platform import restrictions for internal `sys/unix` style packages. Policy decision: we shouldn't vendor golang.org/x/sys/unix in std See https://golang.org/issue/32102 It acts as a regression fixture for `cmd/go`, encoding the command sequence and observable outcomes that should remain stable across future loader, module, workspace, vendor, build, or test-system changes.

## Important APIs/Data Structures
- The dominant command surface is `go list`; these are the `cmd/go` entry points whose behavior this script freezes.
- Important state is pushed through environment variables: `GO111MODULE`. Those knobs select module mode, workspace state, feature flags, or output locations.
- This file does not embed fixtures, so the important state lives in script-harness commands, the working directory, and repository-side testdata referenced by the scenario.

## Control Flow
1. Policy decision: we shouldn't vendor golang.org/x/sys/unix in std See https://golang.org/issue/32102

## Dependencies
- The file is consumed by the `cmd/go` script test harness, so every line uses the txtar-like command language (`env`, `cd`, `stdout`, `stderr`, `cmpenv`, `grep`, `!` for expected failure, and fixture sections introduced by `-- path --`).
- Primary toolchain surface: `go list`.
- Scenario gating depends on environment knobs such as `GO111MODULE`.
- Non-`go` helpers used by the script include `env`, `stdout`, so the test also depends on shell-visible filesystem or process behavior.

## Integration Points
- This script anchors the `prevent_sys_unix_import.txt` regression in the `platform import restrictions for internal `sys/unix` style packages` coverage area of `cmd/go`, so it serves as an executable behavioral contract rather than a reusable program module.

## Risks
- The scenario is regression-oriented, so the main risk is subtle divergence between the script harness assertions and actual `cmd/go` behavior after loader, resolver, or build-graph changes

## Test/Build Signals
- The script issues 1 direct `go` command invocation(s), mixing success paths with expected failures to pin both normal behavior and diagnostics.

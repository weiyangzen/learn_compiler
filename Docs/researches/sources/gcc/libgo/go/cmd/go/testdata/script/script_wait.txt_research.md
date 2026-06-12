# Research: sources/gcc/libgo/go/cmd/go/testdata/script/script_wait.txt

## Purpose
This script test exercises script-test harness wait and synchronization behavior. Starting a background process should clear previous output. It acts as a regression fixture for `cmd/go`, encoding the command sequence and observable outcomes that should remain stable across future loader, module, workspace, vendor, build, or test-system changes.

## Important APIs/Data Structures
- The important API surface is the script-test harness itself, which drives `cmd/go` indirectly through the commands embedded in the file.
- Important state is pushed through environment variables: `GO111MODULE`. Those knobs select module mode, workspace state, feature flags, or output locations.
- This file does not embed fixtures, so the important state lives in script-harness commands, the working directory, and repository-side testdata referenced by the scenario.
- Feature guards such as `[!exec:echo] skip`, `[!exec:false] skip`, `[!exec:sleep] stop` define when the scenario is expected to run, avoiding false negatives on builders that intentionally lack the required capability.

## Control Flow
1. Starting a background process should clear previous output.
2. Wait should set the output to the concatenated outputs of the background programs, in the order in which they were started.
3. The end of the test should interrupt or kill any remaining background programs, but that should not cause the test to fail if it does not care about the exit status of those programs.
4. The run is closed out with `stdout` checks and `!`-prefixed expected failures, so most of the scenario’s value is in user-visible verification rather than setup alone.

## Dependencies
- The file is consumed by the `cmd/go` script test harness, so every line uses the txtar-like command language (`env`, `cd`, `stdout`, `stderr`, `cmpenv`, `grep`, `!` for expected failure, and fixture sections introduced by `-- path --`).
- Scenario gating depends on environment knobs such as `GO111MODULE` and skip/feature guards such as `[!exec:echo] skip`, `[!exec:false] skip`, `[!exec:sleep] stop`.
- Non-`go` helpers used by the script include `env`, `exec`, `stdout`, `wait`, `?`, so the test also depends on shell-visible filesystem or process behavior.

## Integration Points
- This script anchors the `script_wait.txt` regression in the `script-test harness wait and synchronization behavior` coverage area of `cmd/go`, so it serves as an executable behavioral contract rather than a reusable program module.

## Risks
- The scenario is regression-oriented, so the main risk is subtle divergence between the script harness assertions and actual `cmd/go` behavior after loader, resolver, or build-graph changes

## Test/Build Signals
- Execution is gated by `[!exec:echo] skip`, `[!exec:false] skip`, `[!exec:sleep] stop`, which documents the builder features required for the assertions to be valid.
- Observed outputs are validated with `stdout`, so the test is sensitive to exact text, regex shape, and file-content mutations.

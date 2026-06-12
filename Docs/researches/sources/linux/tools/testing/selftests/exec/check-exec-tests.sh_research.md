# Research: sources/linux/tools/testing/selftests/exec/check-exec-tests.sh

## Purpose
KTAP shell tests for exec-check securebits that restrict interpretation of non-executable files and interactive input.

## Important APIs/Data Structures
`set-exec`, `inc`, `script-exec.inc`, `script-noexec.inc`, `ktap_helpers.sh`, direct script execution, indirect interpreter execution, stdin file execution, pipe stdin, and `-c` argument execution.

## Control Flow
Helper functions run scripts directly, indirectly through `inc`, through stdin from files or pipes, or through arbitrary command strings, comparing exit status and output. The script emits a 28-test KTAP plan covering default behavior, `set-exec -f`, `set-exec -i`, and combined `-fi` policy.

## Dependencies
Requires generated `inc`, `set-exec`, sample script files, bash, KTAP helpers, and kernel support for the securebits under test.

## Integration Points
Complements `check-exec.c` by testing real interpreter invocation paths from shell.

## Risks
Suppresses stderr globally, so diagnostic details can be hidden. Exit codes rely on the generated sample tools' contract.

## Test/Build Signals
KTAP plan and `ktap_test_result` output; `ktap_finished` finalizes status.

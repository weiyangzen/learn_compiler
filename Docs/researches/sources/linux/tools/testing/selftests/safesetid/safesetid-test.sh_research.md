# Research: sources/linux/tools/testing/selftests/safesetid/safesetid-test.sh

## Purpose
Provides the kselftest wrapper for the SafeSetID binary, converting non-root execution into the standard skip code.

## Important APIs/Data Structures
Defines `TCID`, `errcode`, `ksft_skip=4`, `check_root()`, and `main_function()`.

## Control Flow
The wrapper checks `id -u`, exits skip if not root, runs `./safesetid-test`, prints a done line, and exits the accumulated error code.

## Dependencies
Depends on bash, `id`, and the generated `safesetid-test` binary in the current directory.

## Integration Points
Connects the root-required C test to the kselftest framework.

## Risks
It does not propagate the binary exit code into `errcode` explicitly after execution if the shell continues, but with normal shell behavior a failing command without `set -e` may still reach the final exit unless the binary terminates the script environment differently.

## Test/Build Signals
Primary signal is wrapper exit: skip code 4 for non-root, otherwise expected zero after the C binary succeeds.

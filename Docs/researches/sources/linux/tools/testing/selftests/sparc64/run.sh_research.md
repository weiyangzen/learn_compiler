# Research: sources/linux/tools/testing/selftests/sparc64/run.sh

## Purpose
This is the top-level sparc64 selftest runner script for the files in this subset.

## Important APIs/data structures
- Runs a subshell with `(cd drivers; ./drivers_test.sh)`.
- Has no local variables or functions.

## Control flow
The script changes into the `drivers` directory and executes `drivers_test.sh`; the subshell exit status becomes this script's exit status.

## Dependencies
It depends on the `drivers` directory existing in the runtime layout and `drivers_test.sh` being executable.

## Integration points
The sparc64 Makefile registers this script as `TEST_PROGS`, so kselftest uses it as the top-level sparc64 runner.

## Risks
There is no path discovery or fallback. Running from an unexpected working directory will fail to enter `drivers`.

## Test/build signals
Runtime signal is entirely delegated to `drivers_test.sh` and `adi-test`; a missing drivers directory or script results in shell failure.

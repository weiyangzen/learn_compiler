# Research: sources/linux/tools/testing/selftests/lib/Makefile

## Purpose
Makefile for selftests under `lib`, currently exposing the bitmap module test shell script without building binaries.

## Important APIs/Data Structures
Defines an empty `all` target and `TEST_PROGS := bitmap.sh`, then includes `../lib.mk`.

## Control Flow
Running make with no target stops at the explicit empty `all`; `run_tests` from `lib.mk` will run `bitmap.sh`.

## Dependencies
Depends on `lib.mk` and the `bitmap.sh` script.

## Integration Points
Connects the bitmap selftest to the common kselftest run/install framework.

## Risks
Because no binary is built, test validity depends entirely on the script and its module helper. The explicit empty `all` prevents accidental `run_tests` behavior.

## Test/Build Signals
`make` should do nothing successfully; `make run_tests` should execute `bitmap.sh` through the common runner.

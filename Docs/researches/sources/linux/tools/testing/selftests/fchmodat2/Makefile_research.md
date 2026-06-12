# Research: sources/linux/tools/testing/selftests/fchmodat2/Makefile

## Purpose
Build rules for the `fchmodat2` syscall selftest with sanitizers enabled.

## Important APIs/Data Structures
Adds `-Wall -O2 -g -fsanitize=address -fsanitize=undefined`, conditionally `-static-libasan` for GCC, sets `TEST_GEN_PROGS := fchmodat2_test`, and includes `../lib.mk`.

## Control Flow
The Makefile compiles `fchmodat2_test.c` into a generated selftest binary with ASan/UBSan instrumentation.

## Dependencies
Requires compiler sanitizer support, kernel headers exposing `__NR_fchmodat2`, and kselftest build infrastructure.

## Integration Points
Registers the syscall selftest under `tools/testing/selftests/fchmodat2`.

## Risks
Static ASan may fail on some toolchains or minimal environments. Sanitizer runtime availability can affect execution.

## Test/Build Signals
Successful build yields `fchmodat2_test`; runtime plan is two tests.

# Research: sources/linux/tools/testing/selftests/tmpfs/Makefile

## Purpose
This Makefile builds the tmpfs selftest programs for this directory.

## Important APIs and Data Structures
It sets `CFLAGS += -Wall -O2`, initializes `TEST_GEN_PROGS`, adds `bug-link-o-tmpfile`, and includes `../lib.mk` to inherit kselftest build and run rules.

## Control Flow
During `make`, kselftest infrastructure compiles each `TEST_GEN_PROGS` entry into the output directory. No custom targets or dependencies are defined beyond the generated program list.

## Dependencies
It depends on the selftests common `lib.mk`, the C compiler, and the local `bug-link-o-tmpfile.c` source.

## Integration Points
It integrates the tmpfs test binary into the broader kselftest build/run framework.

## Risks
The file is intentionally small; adding tests requires updating `TEST_GEN_PROGS`. Compiler flags are directory-wide and may affect future tests.

## Test/Build Signals
A successful build emits the `bug-link-o-tmpfile` binary. Failures are ordinary compile/link failures from the source or inherited `lib.mk` rules.

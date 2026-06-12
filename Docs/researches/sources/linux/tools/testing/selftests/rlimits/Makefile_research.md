# Research: sources/linux/tools/testing/selftests/rlimits/Makefile

## Purpose
This Makefile builds the rlimits selftest executable for the per-user-namespace `RLIMIT_NPROC` scenario.

## Important APIs/Data Structures
The important kselftest build variable is `TEST_GEN_PROGS := rlimits-per-userns`, which marks the generated binary as part of the test set. `CFLAGS += -Wall -O2 -g` enables warnings, optimization, and debug information.

## Control Flow
The file sets local compiler flags, declares the generated test program, and includes `../lib.mk` to inherit the common kselftest rules.

## Dependencies
It depends on the parent selftests `lib.mk` and on `rlimits-per-userns.c` being present in the same directory. The binary uses standard libc and Linux namespace/resource-limit APIs.

## Integration Points
The Makefile integrates the single rlimits test into the Linux selftests build and install flow through `TEST_GEN_PROGS`.

## Risks
There are no custom rules here, so any special linker or privilege assumptions must be handled by the generic kselftest build and by the test binary. The warning level is basic and does not add architecture-specific flags.

## Test/Build Signals
A successful build produces `rlimits-per-userns` under the selftest output directory. Runtime pass/fail signaling comes from the executable's exit status rather than the Makefile.

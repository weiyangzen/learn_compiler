# Research: sources/linux/tools/testing/selftests/intel_pstate/Makefile

## Purpose

This Makefile wires the Intel P-state selftest into kselftest. It builds helper binaries on x86 and registers `run.sh` as the test program.

## Important APIs and Data Structures

- `CFLAGS := $(CFLAGS) -Wall` enables compiler warnings for helper programs.
- `LDLIBS += -lm` links math library support required by `aperf.c`.
- `ARCH` and `ARCH_PROCESSED` normalize `i.86` and `x86_64` to `x86`.
- `TEST_GEN_FILES := msr aperf` is set only for x86.
- `TEST_PROGS := run.sh` registers the shell runner with kselftest.
- `include ../lib.mk` imports common kselftest build rules.

## Control Flow

During make evaluation, the current or supplied architecture is normalized. If it resolves to `x86`, kselftest generates the `msr` and `aperf` binaries. `run.sh` is always listed as the test program, while `../lib.mk` supplies the common rules for generating files and running/installing tests.

## Dependencies

The Makefile depends on `../lib.mk`, the local `aperf.c` and `msr.c` helpers, a C compiler, libm, and an x86 architecture for helper generation.

## Integration Points

It integrates the Intel P-state runtime script with its required helper binaries. The architecture guard aligns build-time helper generation with `run.sh`, which also skips at runtime on non-x86 systems.

## Risks

On non-x86 systems, `run.sh` is still a listed test program but the helper binaries are not generated; the script's runtime architecture check must skip before trying to use them. Any change to helper names must be reflected in both `TEST_GEN_FILES` and `run.sh`.

## Test/Build Signals

On x86, a successful build produces `msr` and `aperf`; on non-x86, those generated files are omitted. Kselftest execution enters through `run.sh`, so runtime skip/fail/pass behavior is controlled by the script.

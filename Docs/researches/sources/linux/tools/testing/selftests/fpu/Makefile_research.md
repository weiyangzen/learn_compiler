# Research: sources/linux/tools/testing/selftests/fpu/Makefile

## Purpose
Builds and registers the FPU kernel-module selftest.

## Important APIs/Data Structures
Sets `LDLIBS := -lm`, declares `test_fpu` as `TEST_GEN_PROGS`, and `run_test_fpu.sh` as `TEST_PROGS`.

## Control Flow
Delegates compilation and test packaging to `../lib.mk`.

## Dependencies
Requires math library for floating-point environment functions used by `test_fpu.c`.

## Integration Points
Makes the shell runner the kselftest entry point while compiling the helper binary it repeatedly launches.

## Risks
If `-lm` is omitted or toolchains handle fenv differently, build or link can fail.

## Test/Build Signals
Build emits `test_fpu`; runtime starts through `run_test_fpu.sh`.

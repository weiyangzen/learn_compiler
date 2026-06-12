# Research: sources/linux/tools/testing/selftests/powerpc/math/fpu_denormal.c

## Purpose
Tests PowerPC FPU handling of denormal floating-point values so kernel/user transitions do not silently normalize, corrupt, or mishandle them.

## Important APIs/Data Structures
Defines `test_denormal_fpu()` and `main()`. It uses `utils.h` harness helpers and local floating-point assembly support indirectly.

## Control Flow
The test constructs denormal input, exercises FPU operations or preservation checks, and returns through `test_harness()` from `main` with failure if the observed value/state differs.

## Dependencies
Includes `stdio.h`, `string.h`, and `utils.h`; linked by the math Makefile with the common harness and FPU support objects.

## Integration Points
Part of `TEST_GEN_PROGS` in the math Makefile and runs alongside syscall, preemption, and signal FPU tests.

## Risks
Denormal behavior is sensitive to FPSCR mode and hardware support. Unsupported or differently configured FPU modes may require skip handling to avoid false failures.

## Test/Build Signals
Build signal is creation of `fpu_denormal`. Runtime signal is a harness pass when denormal values retain expected semantics.

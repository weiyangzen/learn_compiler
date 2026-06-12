# Research: sources/linux/tools/testing/selftests/powerpc/math/fpu_syscall.c

## Purpose
Checks that ordinary syscalls do not corrupt user FPU register state on PowerPC.

## Important APIs/Data Structures
Defines `syscall_fpu()`, `test_syscall_fpu()`, and `main()`. It uses generated/random double arrays and assembly register checkers.

## Control Flow
The test loads known values into FPU registers, performs repeated syscall transitions, then compares FPU registers against the expected values and reports through the harness.

## Dependencies
Uses libc syscall/time/process headers, `utils.h`, `fpu.h`, and `fpu_asm.S` linked by the Makefile.

## Integration Points
Covers the low-cost kernel entry/exit path and complements signal/preemption tests that exercise heavier context save paths.

## Risks
If the syscall chosen is optimized or fails unexpectedly, coverage may be weaker. The test depends on assembly and C agreeing on register-array ordering.

## Test/Build Signals
Successful `fpu_syscall` build and a pass result indicate syscall entry/exit preserves FPU state for the tested workload.

# Research: sources/linux/tools/testing/selftests/powerpc/math/vsx_preempt.c

## Purpose
Stress-tests VSX register preservation across preemption using pthread workers and assembly state checkers.

## Important APIs/Data Structures
Defines `vsx_memcmp()`, `test_preempt_vsx()`, and `main()`, with `PREEMPT_TIME` and `THREAD_FACTOR` controlling stress parameters.

## Control Flow
The test prepares VSX input buffers, launches worker threads that repeatedly call the assembly preemption/check helper, compares stored register images with `vsx_memcmp`, and reports any mismatch.

## Dependencies
Uses pthreads, string/process/time headers, `utils.h`, and `vsx_asm.S` linked by the math Makefile.

## Integration Points
Exercises kernel VSX context-switch handling as part of the math selftest group.

## Risks
VSX availability must be checked before assembly execution. Stress duration and system load influence coverage, and buffer comparison only works if both C and assembly agree on layout.

## Test/Build Signals
Build signal is `vsx_preempt`; runtime pass means no VSX state corruption was detected during the configured preemption interval.

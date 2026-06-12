# Research: sources/linux/tools/testing/selftests/powerpc/math/fpu_preempt.c

## Purpose
Stress-tests FPU register preservation while many threads are preempted and rescheduled for a fixed interval.

## Important APIs/Data Structures
Defines `test_preempt_fpu()` and `main()`, with constants `PREEMPT_TIME` and `THREAD_FACTOR`. It uses FPU randomization and assembly checking helpers.

## Control Flow
The test sizes a workload from CPU/thread factors, starts worker threads that repeatedly load/check FPU state, runs for the preemption window, joins workers, and reports any register mismatch through the harness.

## Dependencies
Uses pthreads, process/wait/time headers, syscalls, `utils.h`, and `fpu.h`; linked with `fpu_asm.S` by the math Makefile.

## Integration Points
Exercises the scheduler/FPU context-switch boundary and shares the same checkers as other FPU math tests.

## Risks
Timing-based stress can be noisy on overloaded systems. Missing CPU affinity or thread-creation failures can reduce coverage, and early macro returns can bypass worker cleanup if not handled carefully.

## Test/Build Signals
Build signal is `fpu_preempt` linking with pthread and assembly support. Runtime signal is no mismatch during the configured preemption duration.

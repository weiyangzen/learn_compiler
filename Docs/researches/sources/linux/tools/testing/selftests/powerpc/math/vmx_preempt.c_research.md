# Research: sources/linux/tools/testing/selftests/powerpc/math/vmx_preempt.c

## Purpose
Stress-tests VMX register preservation across scheduler preemption and context switching.

## Important APIs/Data Structures
Defines `test_preempt_vmx()` and `main()`, with `PREEMPT_TIME` and `THREAD_FACTOR` controlling the worker stress duration and parallelism.

## Control Flow
The test starts multiple pthread workers that repeatedly load/check VMX state while the scheduler preempts them. After the timed interval, it joins workers and reports the first detected corruption.

## Dependencies
Uses pthread, syscall/time/wait libraries and `utils.h`; linked with `vmx_asm.S` by the math Makefile.

## Integration Points
Exercises kernel VMX context-switch save/restore and complements VMX syscall and signal tests.

## Risks
Timing and load affect coverage. VMX feature probing must precede assembly execution, and thread failures can mask scheduler coverage.

## Test/Build Signals
Build signal is `vmx_preempt`. Runtime pass means no VMX register mismatch was observed during the stress window.

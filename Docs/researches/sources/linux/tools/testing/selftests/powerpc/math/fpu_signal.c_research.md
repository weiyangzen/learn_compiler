# Research: sources/linux/tools/testing/selftests/powerpc/math/fpu_signal.c

## Purpose
Verifies that signal delivery and return preserve FPU register state across asynchronous user-space interruption.

## Important APIs/Data Structures
Defines `signal_fpu_sig()`, `test_signal_fpu()`, and `main()`, using `ITERATIONS` and `THREAD_FACTOR` to scale repeated signal injection.

## Control Flow
Worker threads initialize FPU registers, install a signal handler that also exercises or checks FPU state, send/receive signals over multiple iterations, and verify the original register contents after returning from the handler.

## Dependencies
Uses pthreads, syscall/time/wait headers, `utils.h`, `fpu.h`, and the FPU assembly helper object.

## Integration Points
Targets the kernel signal frame save/restore path for floating-point registers within the math selftest suite.

## Risks
Signal timing is inherently racy; handlers must only use safe operations and must not clobber the state being checked except intentionally. Unsupported FPU or signal setup failures should be distinguished from kernel regressions.

## Test/Build Signals
Build signal is the `fpu_signal` binary. Runtime signal is all iterations returning with FPU register comparisons intact.

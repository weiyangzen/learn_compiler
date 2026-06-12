# Research: sources/linux/tools/testing/selftests/powerpc/signal/signal.c

## Purpose
Stress-tests normal signal delivery while vector state is live in user space. This file has 107 lines and is part of the scoped PowerPC selftest subset.

## Important APIs/Data Structures
Functions/entry points: `signal_handler`, `test_signal`, `main`. Data structures: `sigaction`. Key macros/constants: `MAX_ATTEMPT`, `TIMEOUT`.

## Control Flow
`main()` registers the named case with `test_harness`; forks a child process so parent and child can coordinate the kernel-visible state under test; installs signal handlers to inspect or perturb ucontext and restart behavior.

## Dependencies
Explicit includes/imports: `signal.h`, `stdio.h`, `stdlib.h`, `string.h`, `sys/types.h`, `sys/wait.h`, `unistd.h`, `altivec.h`, `utils.h`. Additional dependencies: POSIX signal/ucontext interfaces and PowerPC ABI-specific context layout.

## Integration Points
Integrates with the signal selftest Makefile and assembly helpers, validating kernel signal frame construction, restart handling, and sigreturn validation.

## Risks
signal-frame layout and restart behavior are ABI-sensitive and can fail only on specific endian or bitness combinations; parent/child synchronization must avoid races and must clean up children and IPC resources on failure.

## Test/Build Signals
The binary returns the `test_harness` result and prints pass/fail/skip diagnostics for the named case.

# Research: sources/linux/tools/testing/selftests/powerpc/signal/sigreturn_kernel.c

## Purpose
Tests that sigreturn cannot restore a kernel-mode MSR/NIP context into user execution. This file has 132 lines and is part of the scoped PowerPC selftest subset.

## Important APIs/Data Structures
Functions/entry points: `sigusr1_handler`, `fork_child`, `expect_segv`, `test_sigreturn_kernel`, `main`. Data structures: `sigaction`. Key macros/constants: `_GNU_SOURCE`, `MSR_PR`.

## Control Flow
`main()` registers the named case with `test_harness`; forks a child process so parent and child can coordinate the kernel-visible state under test; installs signal handlers to inspect or perturb ucontext and restart behavior.

## Dependencies
Explicit includes/imports: `stdio.h`, `signal.h`, `stdlib.h`, `sys/types.h`, `sys/wait.h`, `unistd.h`, `utils.h`. Additional dependencies: POSIX signal/ucontext interfaces and PowerPC ABI-specific context layout.

## Integration Points
Integrates with the signal selftest Makefile and assembly helpers, validating kernel signal frame construction, restart handling, and sigreturn validation.

## Risks
signal-frame layout and restart behavior are ABI-sensitive and can fail only on specific endian or bitness combinations; parent/child synchronization must avoid races and must clean up children and IPC resources on failure.

## Test/Build Signals
The binary returns the `test_harness` result and prints pass/fail/skip diagnostics for the named case.

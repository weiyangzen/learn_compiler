# Research: sources/linux/tools/testing/selftests/powerpc/signal/sigfuz.c

## Purpose
Fuzzes PowerPC signal ucontext manipulation, including MSR and transactional memory state, across multiple threads. This file has 325 lines and is part of the scoped PowerPC selftest subset.

## Important APIs/Data Structures
Functions/entry points: `one_in_chance`, `mess_with_tm`, `trap_signal_handler`, `seg_signal_handler`, `signal_fuzzer`, `show_help`, `main`. Data structures: `sigaction`. Key macros/constants: `COUNT_MAX`, `THREADS`, `ARG_MESS_WITH_TM_AT`, `ARG_MESS_WITH_TM_BEFORE`, `ARG_MESS_WITH_MSR_AT`, `ARG_FOREVER`, `ARG_COMPLETE`.

## Control Flow
`main()` registers the named case with `test_harness`; forks a child process so parent and child can coordinate the kernel-visible state under test; installs signal handlers to inspect or perturb ucontext and restart behavior; enters transactional memory paths and checks abort or checkpointed state.

## Dependencies
Explicit includes/imports: `stdio.h`, `limits.h`, `sys/wait.h`, `unistd.h`, `stdlib.h`, `signal.h`, `string.h`, `ucontext.h`, `sys/mman.h`, `pthread.h`, `utils.h`. Additional dependencies: POSIX signal/ucontext interfaces and PowerPC ABI-specific context layout.

## Integration Points
Integrates with the signal selftest Makefile and assembly helpers, validating kernel signal frame construction, restart handling, and sigreturn validation.

## Risks
HTM availability varies by processor, compatibility mode, and synthetic TM behavior; signal-frame layout and restart behavior are ABI-sensitive and can fail only on specific endian or bitness combinations; parent/child synchronization must avoid races and must clean up children and IPC resources on failure.

## Test/Build Signals
The binary returns the `test_harness` result and prints pass/fail/skip diagnostics for the named case. TM abort causes and `TEXASR`/`tcheck` state are important runtime signals.

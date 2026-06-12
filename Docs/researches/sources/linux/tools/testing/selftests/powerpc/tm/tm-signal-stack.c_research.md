# Research: sources/linux/tools/testing/selftests/powerpc/tm/tm-signal-stack.c

## Purpose
Checks signal stack behavior when signal delivery interacts with transactional memory. This file has 77 lines and is part of the scoped PowerPC selftest subset.

## Important APIs/Data Structures
Functions/entry points: `signal_segv`, `tm_signal_stack`, `main`.

## Control Flow
`main()` registers the named case with `test_harness`; forks a child process so parent and child can coordinate the kernel-visible state under test; installs signal handlers to inspect or perturb ucontext and restart behavior; enters transactional memory paths and checks abort or checkpointed state.

## Dependencies
Explicit includes/imports: `unistd.h`, `sys/types.h`, `sys/wait.h`, `stdlib.h`, `stdio.h`, `signal.h`, `utils.h`, `tm.h`. Additional dependencies: HTM instructions, `<asm/tm.h>`, and local TM helpers.

## Integration Points
Integrates with the transactional-memory kselftest suite, shared TM helpers, and assembly snippets that create precise active, suspended, abort, and signal-return states.

## Risks
HTM availability varies by processor, compatibility mode, and synthetic TM behavior; signal-frame layout and restart behavior are ABI-sensitive and can fail only on specific endian or bitness combinations; parent/child synchronization must avoid races and must clean up children and IPC resources on failure.

## Test/Build Signals
The binary returns the `test_harness` result and prints pass/fail/skip diagnostics for the named case. Feature probes may skip on unsupported hardware or kernel configuration. TM abort causes and `TEXASR`/`tcheck` state are important runtime signals.

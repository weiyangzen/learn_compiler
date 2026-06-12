# Research: sources/linux/tools/testing/selftests/powerpc/tm/tm-signal-context-force-tm.c

## Purpose
Mutates signal ucontext MSR state to force transactional bits and verifies kernel rejection or fault behavior. This file has 180 lines and is part of the scoped PowerPC selftest subset.

## Important APIs/Data Structures
Functions/entry points: `usr_signal_handler`, `seg_signal_handler`, `tm_trap_test`, `tm_signal_context_force_tm`, `main`. Data structures: `sigaction`. Key macros/constants: `_GNU_SOURCE`, `COUNT_MAX`, `MSR_TS_S`.

## Control Flow
`main()` registers the named case with `test_harness`; forks a child process so parent and child can coordinate the kernel-visible state under test; installs signal handlers to inspect or perturb ucontext and restart behavior.

## Dependencies
Explicit includes/imports: `stdio.h`, `stdlib.h`, `signal.h`, `string.h`, `ucontext.h`, `unistd.h`, `sys/mman.h`, `tm.h`, `utils.h`, `reg.h`. Additional dependencies: HTM instructions, `<asm/tm.h>`, and local TM helpers.

## Integration Points
Integrates with the transactional-memory kselftest suite, shared TM helpers, and assembly snippets that create precise active, suspended, abort, and signal-return states.

## Risks
signal-frame layout and restart behavior are ABI-sensitive and can fail only on specific endian or bitness combinations; parent/child synchronization must avoid races and must clean up children and IPC resources on failure.

## Test/Build Signals
The binary returns the `test_harness` result and prints pass/fail/skip diagnostics for the named case. Feature probes may skip on unsupported hardware or kernel configuration.

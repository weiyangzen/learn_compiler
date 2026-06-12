# Research: sources/linux/tools/testing/selftests/powerpc/tm/tm-signal-msr-resv.c

## Purpose
Checks reserved MSR bits in transactional signal contexts are not accepted on sigreturn. This file has 74 lines and is part of the scoped PowerPC selftest subset.

## Important APIs/Data Structures
Functions/entry points: `signal_segv`, `signal_usr1`, `tm_signal_msr_resv`, `main`. Data structures: `sigaction`.

## Control Flow
`main()` registers the named case with `test_harness`; installs signal handlers to inspect or perturb ucontext and restart behavior.

## Dependencies
Explicit includes/imports: `stdlib.h`, `stdio.h`, `signal.h`, `unistd.h`, `utils.h`, `tm.h`. Additional dependencies: HTM instructions, `<asm/tm.h>`, and local TM helpers.

## Integration Points
Integrates with the transactional-memory kselftest suite, shared TM helpers, and assembly snippets that create precise active, suspended, abort, and signal-return states.

## Risks
signal-frame layout and restart behavior are ABI-sensitive and can fail only on specific endian or bitness combinations.

## Test/Build Signals
The binary returns the `test_harness` result and prints pass/fail/skip diagnostics for the named case. Feature probes may skip on unsupported hardware or kernel configuration.

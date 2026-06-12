# Research: sources/linux/tools/testing/selftests/powerpc/tm/tm-signal-sigreturn-nt.c

## Purpose
Tests signal return from a handler that observes or modifies nontransactional state after TM-related trapping. This file has 50 lines and is part of the scoped PowerPC selftest subset.

## Important APIs/Data Structures
Functions/entry points: `trap_signal_handler`, `tm_signal_sigreturn_nt`, `main`. Data structures: `sigaction`. Key macros/constants: `_GNU_SOURCE`.

## Control Flow
`main()` registers the named case with `test_harness`; installs signal handlers to inspect or perturb ucontext and restart behavior; enters transactional memory paths and checks abort or checkpointed state.

## Dependencies
Explicit includes/imports: `stdio.h`, `stdlib.h`, `signal.h`, `utils.h`, `tm.h`. Additional dependencies: HTM instructions, `<asm/tm.h>`, and local TM helpers.

## Integration Points
Integrates with the transactional-memory kselftest suite, shared TM helpers, and assembly snippets that create precise active, suspended, abort, and signal-return states.

## Risks
HTM availability varies by processor, compatibility mode, and synthetic TM behavior; signal-frame layout and restart behavior are ABI-sensitive and can fail only on specific endian or bitness combinations.

## Test/Build Signals
The binary returns the `test_harness` result and prints pass/fail/skip diagnostics for the named case. Feature probes may skip on unsupported hardware or kernel configuration. TM abort causes and `TEXASR`/`tcheck` state are important runtime signals.

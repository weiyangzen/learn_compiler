# Research: sources/linux/tools/testing/selftests/powerpc/tm/tm-signal-context-chk-vsx.c

## Purpose
Validates signal ucontext preservation of nonvolatile VSX/FPR-overlap registers during transactional signal delivery. This file has 185 lines and is part of the scoped PowerPC selftest subset.

## Important APIs/Data Structures
Functions/entry points: `tm_signal_self_context_load`, `signal_usr1`, `tm_signal_context_chk`, `main`. Data structures: `sigaction`. Key macros/constants: `MAX_ATTEMPT`, `NV_VSX_REGS`, `VSX20`, `FPR20`.

## Control Flow
`main()` registers the named case with `test_harness`; installs signal handlers to inspect or perturb ucontext and restart behavior.

## Dependencies
Explicit includes/imports: `stdlib.h`, `stdio.h`, `string.h`, `signal.h`, `unistd.h`, `altivec.h`, `utils.h`, `tm.h`. Additional dependencies: HTM instructions, `<asm/tm.h>`, and local TM helpers.

## Integration Points
Integrates with the transactional-memory kselftest suite, shared TM helpers, and assembly snippets that create precise active, suspended, abort, and signal-return states.

## Risks
signal-frame layout and restart behavior are ABI-sensitive and can fail only on specific endian or bitness combinations.

## Test/Build Signals
The binary returns the `test_harness` result and prints pass/fail/skip diagnostics for the named case. Feature probes may skip on unsupported hardware or kernel configuration.

# Research: sources/linux/tools/testing/selftests/powerpc/tm/tm-syscall.c

## Purpose
Stress-tests syscalls from active and suspended transactions using both sc and scv where available. This file has 128 lines and is part of the scoped PowerPC selftest subset.

## Important APIs/Data Structures
Functions/entry points: `getppid_tm`, `tm_syscall`, `main`. Data structures: `timeval`. Key macros/constants: `PPC_FEATURE2_SCV`, `TEST_DURATION`.

## Control Flow
`main()` registers the named case with `test_harness`; enters transactional memory paths and checks abort or checkpointed state.

## Dependencies
Explicit includes/imports: `stdio.h`, `unistd.h`, `sys/syscall.h`, `asm/tm.h`, `sys/time.h`, `stdlib.h`, `utils.h`, `tm.h`. Additional dependencies: HTM instructions, `<asm/tm.h>`, and local TM helpers.

## Integration Points
Integrates with the transactional-memory kselftest suite, shared TM helpers, and assembly snippets that create precise active, suspended, abort, and signal-return states.

## Risks
HTM availability varies by processor, compatibility mode, and synthetic TM behavior.

## Test/Build Signals
The binary returns the `test_harness` result and prints pass/fail/skip diagnostics for the named case. Feature probes may skip on unsupported hardware or kernel configuration. TM abort causes and `TEXASR`/`tcheck` state are important runtime signals.

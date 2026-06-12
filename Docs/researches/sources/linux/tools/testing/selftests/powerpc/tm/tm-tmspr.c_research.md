# Research: sources/linux/tools/testing/selftests/powerpc/tm/tm-tmspr.c

## Purpose
Validates TFHAR, TFIAR, and TEXASR transactional special-purpose register behavior. This file has 144 lines and is part of the scoped PowerPC selftest subset.

## Important APIs/Data Structures
Functions/entry points: `tfiar_tfhar`, `texasr`, `test_tmspr`, `main`. Key macros/constants: `_GNU_SOURCE`.

## Control Flow
`main()` registers the named case with `test_harness`; enters transactional memory paths and checks abort or checkpointed state.

## Dependencies
Explicit includes/imports: `stdio.h`, `stdlib.h`, `unistd.h`, `pthread.h`, `string.h`, `utils.h`, `tm.h`. Additional dependencies: HTM instructions, `<asm/tm.h>`, and local TM helpers.

## Integration Points
Integrates with the transactional-memory kselftest suite, shared TM helpers, and assembly snippets that create precise active, suspended, abort, and signal-return states.

## Risks
HTM availability varies by processor, compatibility mode, and synthetic TM behavior.

## Test/Build Signals
The binary returns the `test_harness` result and prints pass/fail/skip diagnostics for the named case. Feature probes may skip on unsupported hardware or kernel configuration. TM abort causes and `TEXASR`/`tcheck` state are important runtime signals.

# Research: sources/linux/tools/testing/selftests/powerpc/tm/tm-vmxcopy.c

## Purpose
Checks VMX state copying across transactional boundaries and memory protection changes. This file has 105 lines and is part of the scoped PowerPC selftest subset.

## Important APIs/Data Structures
Functions/entry points: `test_vmxcopy`, `main`.

## Control Flow
`main()` registers the named case with `test_harness`; enters transactional memory paths and checks abort or checkpointed state.

## Dependencies
Explicit includes/imports: `inttypes.h`, `stdio.h`, `stdlib.h`, `unistd.h`, `sys/mman.h`, `string.h`, `assert.h`, `tm.h`, `utils.h`. Additional dependencies: HTM instructions, `<asm/tm.h>`, and local TM helpers.

## Integration Points
Integrates with the transactional-memory kselftest suite, shared TM helpers, and assembly snippets that create precise active, suspended, abort, and signal-return states.

## Risks
HTM availability varies by processor, compatibility mode, and synthetic TM behavior.

## Test/Build Signals
The binary returns the `test_harness` result and prints pass/fail/skip diagnostics for the named case. Feature probes may skip on unsupported hardware or kernel configuration. TM abort causes and `TEXASR`/`tcheck` state are important runtime signals.

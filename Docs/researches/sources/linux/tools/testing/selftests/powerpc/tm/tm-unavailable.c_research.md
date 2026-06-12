# Research: sources/linux/tools/testing/selftests/powerpc/tm/tm-unavailable.c

## Purpose
Tests facility-unavailable exceptions for FPU, VMX, and VSX use inside transactions. This file has 411 lines and is part of the scoped PowerPC selftest subset.

## Important APIs/Data Structures
Functions/entry points: `expecting_failure`, `is_failure`, `test_fp_vec`, `tm_unavailable_test`, `main`. Data structures: `Flags`. Key macros/constants: `_GNU_SOURCE`, `DEBUG`, `FP_UNA_EXCEPTION`, `VEC_UNA_EXCEPTION`, `VSX_UNA_EXCEPTION`, `NUM_EXCEPTIONS`, `err_at_line`, `pr_warn`, `pr_err`.

## Control Flow
`main()` registers the named case with `test_harness`; enters transactional memory paths and checks abort or checkpointed state.

## Dependencies
Explicit includes/imports: `error.h`, `stdio.h`, `stdlib.h`, `unistd.h`, `inttypes.h`, `stdbool.h`, `pthread.h`, `sched.h`, `tm.h`. Additional dependencies: HTM instructions, `<asm/tm.h>`, and local TM helpers.

## Integration Points
Integrates with the transactional-memory kselftest suite, shared TM helpers, and assembly snippets that create precise active, suspended, abort, and signal-return states.

## Risks
HTM availability varies by processor, compatibility mode, and synthetic TM behavior.

## Test/Build Signals
The binary returns the `test_harness` result and prints pass/fail/skip diagnostics for the named case. Feature probes may skip on unsupported hardware or kernel configuration. TM abort causes and `TEXASR`/`tcheck` state are important runtime signals.

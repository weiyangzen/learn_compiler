# Research: sources/gcc/libgomp/testsuite/libgomp.oacc-c-c++-common/lib-95.c

## Purpose
Fortran version at libgomp.oacc-fortran/acc-memcpy-2.f90. It targets one narrow runtime behavior rather than a full algorithm, which makes the test useful as a regression guard for libgomp API semantics.

## Important APIs and Data Structures
OpenACC runtime calls `acc_create_async`, `acc_memcpy_to_device_async`, `acc_deviceptr`, `acc_wait`, `acc_update_self_async`, `acc_delete_async`.

## Control Flow
Execution is centered in `main`, which performs setup, runs the operation under test, and validates the result before returning. The control path is a direct API scenario: select or allocate runtime resources, invoke one or more OpenACC library calls, and then check presence bits, copied values, pointer identity, or expected diagnostics. Validation is guarded with explicit `abort()` checks, which makes the test fail fast on the first mismatched runtime state or value.

## Dependencies
Direct includes: `<string.h>`, `<stdlib.h>`, `<openacc.h>`.

## Integration Points
The main integration point is the libgomp OpenACC runtime API surface, including device lifecycle, mapping tables, async queues, and memory-transfer primitives. Conditional checks gated by `ACC_MEM_SHARED` mean the same source intentionally accepts different pointer identities or presence semantics on shared-memory versus discrete-memory targets.

## Risks
The file is primarily a regression guard, so its main risk is silent behavioral drift in libgomp or GCC lowering that still compiles but changes runtime state or diagnostics.

## Test/Build Signals
Execution mode directives: `run`. The source contains `dg-skip-if` guards, so target capabilities and `ACC_MEM_SHARED` configuration are part of the intended contract.

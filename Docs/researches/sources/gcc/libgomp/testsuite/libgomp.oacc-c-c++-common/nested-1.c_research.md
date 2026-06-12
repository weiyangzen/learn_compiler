# Research: sources/gcc/libgomp/testsuite/libgomp.oacc-c-c++-common/nested-1.c

## Purpose
Exercises nested OpenACC data and compute regions. The file is aimed at data-environment nesting rules: inner regions should reuse outer mappings when appropriate and release them when ownership ends.

## Important APIs and Data Structures
OpenACC directives used here: `#pragma acc data copyin (a[0:N]) copyout (b[0:N])`, `#pragma acc parallel`, `#pragma acc data present_or_copyin (a[0:N]) copyout (b[0:N])`, `#pragma acc data copyin (a[0:N]) present_or_copyout (b[0:N])`, `#pragma acc data copy (a[0:N]) copyout (b[0:N])`, `#pragma acc data present_or_copy (a[0:N]) present_or_copy (b[0:N])`, `#pragma acc data copyin (a[0:N]) create (c[0:N]) copyout (b[0:N])`, `#pragma acc data copyin (a[0:N]) present_or_create (c[0:N]) copyout (b[0:N])`, ....
OpenACC runtime calls `acc_is_present`, `acc_copyin`, `acc_delete`, `acc_malloc`, `acc_map_data`, `acc_deviceptr`, `acc_unmap_data`, `acc_free`, `acc_memcpy_from_device`.

## Control Flow
Execution is centered in `main`, which performs setup, runs the operation under test, and validates the result before returning. The file nests `data`, `parallel`, or `kernels` constructs to verify that inner regions see the expected mappings and that mappings disappear when the owning region exits. Validation is guarded with explicit `abort()` checks, which makes the test fail fast on the first mismatched runtime state or value.

## Dependencies
Direct includes: `<openacc.h>`, `<string.h>`, `<stdio.h>`, `<stdlib.h>`, `<stdbool.h>`.

## Integration Points
Integration is between region-scoped data environments and inner compute constructs, with presence queries used to observe lifetime boundaries. Conditional checks gated by `ACC_MEM_SHARED` mean the same source intentionally accepts different pointer identities or presence semantics on shared-memory versus discrete-memory targets.

## Risks
The file is primarily a regression guard, so its main risk is silent behavioral drift in libgomp or GCC lowering that still compiles but changes runtime state or diagnostics.

## Test/Build Signals
Execution mode directives: `run`. The source contains `dg-skip-if` guards, so target capabilities and `ACC_MEM_SHARED` configuration are part of the intended contract.

# Research: sources/gcc/libgomp/testsuite/libgomp.oacc-c-c++-common/no_create-1.c

## Purpose
Test 'no_create' clause on compute construct, with data present on the device. The central question is whether `no_create` truly suppresses allocation while still allowing access to already-present data.

## Important APIs and Data Structures
OpenACC directives used here: `#pragma acc parallel no_create(var, arr[0:N]) copyout(devptr)`, `#pragma acc parallel no_create(var, arr[0:N]) copyout(devptr) async`, `#pragma acc wait`.
OpenACC runtime calls `acc_copyin`, `acc_hostptr`, `acc_delete`.
Key compile-time constants/macros: `N`.

## Control Flow
The file defines helper routines `arr`, and `main` drives the end-to-end test sequence. The sequence deliberately toggles whether data is already present before entering a `no_create` region, then inspects resulting device pointers or copied values to distinguish present-path behavior from host fallback.

## Dependencies
Direct includes: `<stdlib.h>`, `<stdio.h>`, `<openacc.h>`.

## Integration Points
The key integration point is how `no_create` clauses feed into device-pointer lookup and implicit mapping rules on compute and data regions. Conditional checks gated by `ACC_MEM_SHARED` mean the same source intentionally accepts different pointer identities or presence semantics on shared-memory versus discrete-memory targets.

## Risks
The main risk is accidental implicit mapping: if the compiler/runtime creates data despite `no_create`, pointer identity checks can still look superficially plausible on shared-memory targets.

## Test/Build Signals
The pass condition is the usual self-checking run: the program returns successfully only if all invariants hold.

# Research: sources/gcc/libgomp/testsuite/libgomp.oacc-c-c++-common/data-1.c

## Purpose
This run test exercises `data` region mapping clauses for plain scalars and explicitly distinguishes shared-memory from discrete-device behavior through `ACC_MEM_SHARED`.

## Important APIs/Data Structures
Local functions: `is_mapped`, `main`. Key OpenACC directives here are `#pragma acc data copyin (i, j)`, `#pragma acc data copyout (i, j)`, `#pragma acc parallel present (i, j)`, `#pragma acc data create (i, j)`, `#pragma acc data present_or_copyin (i, j)`, `#pragma acc data present_or_copyout (i, j)`, and 4 more. Runtime/library entry points referenced directly include `acc_is_present`. The `ACC_MEM_SHARED` macro gates several assertions, so host-shared and discrete-device behavior are both part of the contract. Direct includes in this file are `#include <stdlib.h>`, `#include <openacc.h>`.

## Control Flow
The file repeatedly reinitializes global `i` and local `j`, enters a `data` region under a different clause combination each time, optionally launches a nested `parallel present` region, and then checks both values and mapping presence through `is_mapped()`.

## Dependencies
Compile-time dependencies are the listed headers `<stdlib.h>`, `<openacc.h>`. Dejagnu metadata in the header uses `dg-do`, which is part of how the testsuite selects devices, expected failures, output matching, or extra compiler flags.

## Integration Points
The main integration point is libgomp's device mapping table: these tests rely on mappings created in one directive or API call being visible to later compute, update, or teardown operations. It primarily integrates with the explicit `parallel` execution path and its associated data-clause lowering.

## Risks
The main risks are clause-specific copy-back mistakes and incorrect handling of scalars in the present table. Because the test covers `copyin`, `copyout`, `copy`, `create`, `present`, and the `present_or_*` family, it is sensitive to both mapping lifetime and host/device coherence.

## Test/Build Signals
A passing run requires every mapping-state predicate and every scalar value check to match the expected shared-memory or discrete-device semantics. The main signal is successful compilation followed by completion without triggering the file's `abort`, `assert`, or `__builtin_abort` checks.

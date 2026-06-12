# Research: sources/gcc/libgomp/testsuite/libgomp.oacc-c-c++-common/kernels-loop-clauses.c

## Purpose
This run test ensures loop clauses `auto`, `independent`, and `seq` are accepted and honored inside `kernels` regions.

## Important APIs/Data Structures
Local functions: `check`, `main`. Key OpenACC directives here are `#pragma acc kernels copy(a)`, `#pragma acc loop auto`, `#pragma acc kernels copyout(a)`, `#pragma acc loop independent`, `#pragma acc kernels present_or_copy(a)`, `#pragma acc loop seq`, and 1 more. Direct includes in this file are `#include <assert.h>`.

## Control Flow
`main` runs four small kernels over arrays `a` and `b`, using a different loop clause combination each time, and calls `check` after each region to compare the resulting array against the reference.

## Dependencies
Compile-time dependencies are the listed headers `<assert.h>`.

## Integration Points
The main integration point is libgomp's device mapping table: these tests rely on mappings created in one directive or API call being visible to later compute, update, or teardown operations. It primarily integrates with the `kernels` analysis/decomposition path rather than only the explicit `parallel loop` path.

## Risks
The risk is clause-specific parsing or analysis drift inside `kernels`, where loop clauses are handled by a different path than under `parallel loop`.

## Test/Build Signals
Success means each clause variant produces the same deterministic array contents as the host reference. The main signal is successful compilation followed by completion without triggering the file's `abort`, `assert`, or `__builtin_abort` checks.

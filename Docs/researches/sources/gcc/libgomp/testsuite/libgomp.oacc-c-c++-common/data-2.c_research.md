# Research: sources/gcc/libgomp/testsuite/libgomp.oacc-c-c++-common/data-2.c

## Purpose
This directive-only counterpart to `data-2-lib.c` validates asynchronous unstructured data regions expressed with `enter data`, `exit data`, `update`, `wait`, and `parallel present` pragmas.

## Important APIs/Data Structures
Local functions: `main`. Key OpenACC directives here are `#pragma acc enter data copyin (a[0:N]) async`, `#pragma acc enter data copyin (b[0:N]) async`, `#pragma acc enter data copyin (N) async`, `#pragma acc parallel present (a[0:N], b[0:N], N) async`, `#pragma acc loop`, `#pragma acc update self (a[0:N]) async`, and 35 more. Direct includes in this file are `#include <stdlib.h>`, `#include <assert.h>`.

## Control Flow
`main` progresses through several phases: initial async copyin and update-self validation, a multi-queue fan-out over arrays `b`, `c`, and `d`, and finally a dependency chain that combines those partial results into `e` before asynchronous copyout and deletion of `N`.

## Dependencies
Compile-time dependencies are the listed headers `<stdlib.h>`, `<assert.h>`. The runtime queue model is a functional dependency: async queue IDs and waits must be honored consistently across compute and data directives.

## Integration Points
The main integration point is libgomp's device mapping table: these tests rely on mappings created in one directive or API call being visible to later compute, update, or teardown operations. It primarily integrates with the explicit `parallel` execution path and its associated data-clause lowering.

## Risks
The main failure modes are queue dependencies being ignored, data exiting before dependent kernels finish, and mismatch between `wait (...)` clauses on compute constructs and the runtime queue graph.

## Test/Build Signals
A good run keeps every `assert` satisfied after each phase, especially the final `e[i] == 11.0` check that depends on four earlier async computations. The main signal is successful compilation followed by completion without triggering the file's `abort`, `assert`, or `__builtin_abort` checks.

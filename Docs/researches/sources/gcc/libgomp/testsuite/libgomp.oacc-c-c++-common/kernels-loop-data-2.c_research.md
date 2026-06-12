# Research: sources/gcc/libgomp/testsuite/libgomp.oacc-c-c++-common/kernels-loop-data-2.c

## Purpose
These tests validate the common case of loops executed inside `kernels` regions, with variants for explicit dimensions, odd trip counts, nested loops, external data regions, and pre-existing device mappings.

## Important APIs/Data Structures
Local functions: `main`. Key OpenACC directives here are `#pragma acc data copyout (a[0:N])`, `#pragma acc kernels present (a[0:N])`, `#pragma acc data copyout (b[0:N])`, `#pragma acc kernels present (b[0:N])`, `#pragma acc data copyin (a[0:N], b[0:N]) copyout (c[0:N])`, `#pragma acc kernels present (a[0:N], b[0:N], c[0:N])`. Direct includes in this file are `#include <stdlib.h>`.

## Control Flow
Most variants allocate arrays, populate one or two inputs on the host or device, run one or more `kernels` regions that fill or combine arrays, and then compare the result against a simple arithmetic reference. `kernels-loop-2.c` adds explicit `num_gangs`, `num_workers`, and `vector_length` settings; `kernels-loop-n.c` varies the trip count through a helper argument; `kernels-loop-nest.c` uses a 2-D matrix; and the `data*` variants split mapping lifetime across `data`, `enter data`, `exit data`, or `update device`.

## Dependencies
Compile-time dependencies are the listed headers `<stdlib.h>`.

## Integration Points
The main integration point is libgomp's device mapping table: these tests rely on mappings created in one directive or API call being visible to later compute, update, or teardown operations. It primarily integrates with the `kernels` analysis/decomposition path rather than only the explicit `parallel loop` path.

## Risks
The common risks are wrong loop analysis for large or non-divisible trip counts, incorrect reuse of present mappings across multiple kernels, and failure to respect runtime-supplied dimension clauses. `kernels-loop-g.c` specifically adds debug-info coverage on top of the shared `kernels-loop.c` body.

## Test/Build Signals
These are run tests. Success means the arithmetic identity `c[i] == a[i] + b[i]` or the file-specific fill pattern holds for every element after the relevant copyout. The main signal is successful compilation followed by completion without triggering the file's `abort`, `assert`, or `__builtin_abort` checks.

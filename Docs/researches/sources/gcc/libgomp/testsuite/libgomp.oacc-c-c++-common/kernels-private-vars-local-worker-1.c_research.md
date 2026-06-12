# Research: sources/gcc/libgomp/testsuite/libgomp.oacc-c-c++-common/kernels-private-vars-local-worker-1.c

## Purpose
These diagnostic-heavy run tests verify that worker-private locals declared in an inner scope are broadcast correctly to vector-partitioned code during kernels decomposition.

## Important APIs/Data Structures
Local functions: `main`. Key OpenACC directives here are `#pragma acc kernels copy(arr) /* { dg-line l_compute[incr c_compute] } */`, `#pragma acc loop gang(num:32) /* { dg-line l_loop_i[incr c_loop_i] } */`, `#pragma acc loop worker(num:32) /* { dg-line l_loop_j[incr c_loop_j] } */`, `#pragma acc loop vector(length:32) /* { dg-line l_loop_k[incr c_loop_k] } */`. Direct includes in this file are `#include <assert.h>`.

## Control Flow
Each file launches a three-level gang/worker/vector nest over a large flat array. The first variant uses back-to-back worker loops that each declare their own local `x`, while the second variant keeps two vector loops inside the same worker iteration and mutates `x` between them. `main` then recomputes the expected formula on the host and checks every array entry.

## Dependencies
Compile-time dependencies are the listed headers `<assert.h>`. Dejagnu metadata in the header uses `dg-additional-options`, `dg-prune-output`, `dg-line`, `dg-message`, `dg-note`, `dg-optimized`, which is part of how the testsuite selects devices, expected failures, output matching, or extra compiler flags.

## Integration Points
It primarily integrates with the `kernels` analysis/decomposition path rather than only the explicit `parallel loop` path.

## Risks
The main risk is incorrect privatization or broadcast of locals declared below the gang loop but above the vector loop. The dense `dg-note` annotations show the compiler must also keep its decomposition diagnostics stable while doing so.

## Test/Build Signals
A passing run means every array element matches the derived expression involving both worker-local formulas, and the expected privatization/decomposition notes remain present. Compiler options and effective-target filters in the header are part of the build signal; this file is only meaningful when the requested offload/runtime features are present.

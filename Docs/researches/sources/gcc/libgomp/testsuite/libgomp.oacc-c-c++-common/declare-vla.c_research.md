# Research: sources/gcc/libgomp/testsuite/libgomp.oacc-c-c++-common/declare-vla.c

## Purpose
This file verifies that OpenACC `declare` works with variable-length arrays and still cooperates with kernels decomposition diagnostics.

## Important APIs/Data Structures
Local functions: `f`, `f_data`, `main`. Key OpenACC directives here are `#pragma acc declare copy(A)`, `#pragma acc kernels /* { dg-line l_compute[incr c_compute] } */`, `#pragma acc update host(A)`, `#pragma acc data`. Direct includes in this file are `#include <assert.h>`.

## Control Flow
Functions `f` and `f_data` each create a VLA `A[N]`, mark it with `#pragma acc declare copy(A)`, fill it on the host, overwrite it in a `kernels` region, and then issue `update host(A)` before asserting the result. The second function nests the same flow inside a `data` region.

## Dependencies
Compile-time dependencies are the listed headers `<assert.h>`. Dejagnu metadata in the header uses `dg-additional-options`, `dg-prune-output`, `dg-line`, `dg-message`, `dg-note`, `dg-optimized`, `dg-bogus`, which is part of how the testsuite selects devices, expected failures, output matching, or extra compiler flags.

## Integration Points
The main integration point is libgomp's device mapping table: these tests rely on mappings created in one directive or API call being visible to later compute, update, or teardown operations. It primarily integrates with the `kernels` analysis/decomposition path rather than only the explicit `parallel loop` path. OpenACC declaration mapping is the integration boundary: data declared in one lexical scope must stay accessible across later kernels, routines, or helper calls.

## Risks
The core risk is that compiler passes which make captured variables addressable during kernels decomposition mishandle VLA storage duration or fail to preserve the declared mapping semantics.

## Test/Build Signals
The test expects both numerical correctness and the optimizer/decomposition notes named in the `dg-note` and `dg-optimized` directives. Compiler options and effective-target filters in the header are part of the build signal; this file is only meaningful when the requested offload/runtime features are present.

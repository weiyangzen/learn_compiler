# Research: sources/gcc/libgomp/testsuite/libgomp.oacc-c-c++-common/kernels-decompose-1.c

## Purpose
This is a comprehensive regression test for the `--param=openacc-kernels=decompose` pipeline, covering addressability adjustments, partition splitting, privatization diagnostics, and several historical PRs.

## Important APIs/Data Structures
Local functions: `f1`, `f2`, `main`. Key OpenACC directives here are `#pragma acc kernels /* { dg-line l_compute[incr c_compute] } */`, `#pragma acc loop independent gang /* { dg-line l_loop_i[incr c_loop_i] } */`, `#pragma acc loop /* { dg-line l_loop_c[incr c_loop_c] } */`, `#pragma acc loop independent reduction(*: f2) /* { dg-line l_loop_c[incr c_loop_c] } */`, `#pragma acc loop seq /* { dg-line l_loop_c[incr c_loop_c] } */`, `#pragma acc data`. Direct includes in this file are `#include <assert.h>`.

## Control Flow
The file is organized into helper routines `f1` and `f2`. `f1` mixes gang-single code with forwarded loops, reductions, loop-carried temporaries, and global updates inside one `kernels` region; `f2` exercises decomposition inside an enclosing `data` region. Each phase validates a concrete numerical invariant after decomposition has transformed the region.

## Dependencies
Compile-time dependencies are the listed headers `<assert.h>`. Dejagnu metadata in the header uses `dg-additional-options`, `dg-prune-output`, `dg-line`, `dg-message`, `dg-note`, `dg-optimized`, `dg-bogus`, which is part of how the testsuite selects devices, expected failures, output matching, or extra compiler flags.

## Integration Points
It primarily integrates with the `kernels` analysis/decomposition path rather than only the explicit `parallel loop` path.

## Risks
The risk is broad: decomposition can make variables addressable incorrectly, choose the wrong parallelism for forwarded loops, or split gang-single and parloops parts at the wrong boundary. The numerous `dg-note` and `dg-optimized` markers show this file is as much about compiler analysis shape as runtime behavior.

## Test/Build Signals
Success requires both runtime correctness and the expected optimizer/decomposition diagnostics. Compiler options and effective-target filters in the header are part of the build signal; this file is only meaningful when the requested offload/runtime features are present.

# Research: sources/gcc/libgomp/testsuite/libgomp.oacc-c-c++-common/kernels-private-vars-loop-gang-4.c

## Purpose
Test of gang-private addressable variable declared on loop directive, with broadcasting to partitioned workers. The runtime result is validated against a host-side recomputation of the same index formula, so the file guards against both wrong privatization and wrong broadcast semantics across partition levels.

## Important APIs and Data Structures
OpenACC directives used here: `#pragma acc kernels copy(arr) /* { dg-line l_compute[incr c_compute] } */`, `#pragma acc loop gang(num:32) private(x) /* { dg-line l_loop_i[incr c_loop_i] } */`, `#pragma acc loop worker(num:32) /* { dg-line l_loop_j[incr c_loop_j] } */`.

## Control Flow
Execution is centered in `main`, which performs setup, runs the operation under test, and validates the result before returning. The core region is a `kernels` construct; the test initializes host buffers, enters decomposed gang/worker/vector loop nests, and then checks that privatized values propagate correctly into the final array state. Validation is mostly expressed through `assert`, so the program stops at the first broken invariant.

## Dependencies
Direct includes: `<assert.h>`.

## Integration Points
This file is coupled to GCC/libgomp kernels decomposition and OpenACC privatization analysis; many `dg-note` annotations document the compiler decisions expected during lowering.

## Risks
These tests are fragile to compiler changes in addressability or privatization heuristics because they encode both runtime values and optimization notes about candidate promotion.

## Test/Build Signals
Extra compile/offload options: `--param=openacc-kernels=decompose`, `-fopt-info-omp-all`, `-foffload=-fopt-info-omp-all`, `--param=openacc-privatization=noisy`, `-foffload=--param=openacc-privatization=noisy`. Compiler-side notes, warnings, or optimization markers are part of the test oracle, not just the runtime result.

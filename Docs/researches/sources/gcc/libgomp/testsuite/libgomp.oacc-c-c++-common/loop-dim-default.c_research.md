# Research: sources/gcc/libgomp/testsuite/libgomp.oacc-c-c++-common/loop-dim-default.c

## Purpose
Exercises OpenACC loop partitioning behavior and validates how gangs, workers, vectors, or reductions are assigned. The test turns hardware-partition identifiers into observable integers so loop scheduling decisions become directly checkable from host code.

## Important APIs and Data Structures
OpenACC directives used here: `#pragma acc routine`, `#pragma acc parallel copyout (ary)`, `#pragma acc loop gang (static:1)`, `#pragma acc loop worker`, `#pragma acc loop vector`.
OpenACC runtime calls `acc_on_device`.
Key compile-time constants/macros: `N`.

## Control Flow
The file defines helper routines `__attribute__`, `check`, `gangs`, `g`, `printf`, `test_1`, and `main` drives the end-to-end test sequence. The test records gang/worker/vector coordinates with `__builtin_goacc_parlevel_id`, stores or sums them, and compares the observed layout with a host-computed expectation.

## Dependencies
Direct includes: `<openacc.h>`, `<string.h>`, `<stdio.h>`, `<gomp-constants.h>`. Loop-layout tests depend on `gomp-constants.h` for `GOMP_DIM_GANG`, `GOMP_DIM_WORKER`, and `GOMP_DIM_VECTOR`.

## Integration Points
The test sits at the compiler/runtime boundary: the compiler must assign loop partitioning as requested, and the runtime must expose the resulting gang/worker/vector ids consistently. Radeon/GCN special cases acknowledge backend-specific worker or vector limitations.

## Risks
Expected coordinates assume a specific partitioning policy; backend-specific caps such as reduced worker counts or disabled vector partitioning can legitimately change the observed layout if guards are wrong.

## Test/Build Signals
Extra compile/offload options: `-fopenacc-dim=16:16`.

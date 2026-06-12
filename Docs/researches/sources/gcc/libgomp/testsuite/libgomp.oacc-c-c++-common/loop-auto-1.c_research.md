# Research: sources/gcc/libgomp/testsuite/libgomp.oacc-c-c++-common/loop-auto-1.c

## Purpose
Exercises OpenACC loop partitioning behavior and validates how gangs, workers, vectors, or reductions are assigned. The test turns hardware-partition identifiers into observable integers so loop scheduling decisions become directly checkable from host code.

## Important APIs and Data Structures
OpenACC directives used here: `#pragma acc routine seq`, `#pragma acc parallel num_workers (32) vector_length(32) copy(ary[0:size]) firstprivate (size)`, `#pragma acc loop gang`, `#pragma acc loop auto`, `#pragma acc loop worker`, `#pragma acc loop vector`, `#pragma acc parallel num_gangs (32) num_workers (32) vector_length(32) copy(ary[0:size]) firstprivate (size)`, `#pragma acc parallel vector_length(32) copy(ary[0:size]) firstprivate (size)`, ....
OpenACC runtime calls `acc_on_device`.
Key compile-time constants/macros: `N`.

## Control Flow
The file defines helper routines `check`, `workers`, `printf`, `__attribute__`, `clear`, `vector_1`, `vector_2`, `worker_1`, `gang_1`, `gang_2`, `gang_3`, `gang_4`, and `main` drives the end-to-end test sequence. The test records gang/worker/vector coordinates with `__builtin_goacc_parlevel_id`, stores or sums them, and compares the observed layout with a host-computed expectation.

## Dependencies
Direct includes: `<stdio.h>`, `<openacc.h>`, `<gomp-constants.h>`. Loop-layout tests depend on `gomp-constants.h` for `GOMP_DIM_GANG`, `GOMP_DIM_WORKER`, and `GOMP_DIM_VECTOR`.

## Integration Points
The test sits at the compiler/runtime boundary: the compiler must assign loop partitioning as requested, and the runtime must expose the resulting gang/worker/vector ids consistently. Radeon/GCN special cases acknowledge backend-specific worker or vector limitations.

## Risks
Expected coordinates assume a specific partitioning policy; backend-specific caps such as reduced worker counts or disabled vector partitioning can legitimately change the observed layout if guards are wrong.

## Test/Build Signals
Extra compile/offload options: `-fopenacc-dim=32`, `-Wopenacc-parallelism`. The source contains `dg-skip-if` guards, so target capabilities and `ACC_MEM_SHARED` configuration are part of the intended contract. Compiler-side notes, warnings, or optimization markers are part of the test oracle, not just the runtime result.

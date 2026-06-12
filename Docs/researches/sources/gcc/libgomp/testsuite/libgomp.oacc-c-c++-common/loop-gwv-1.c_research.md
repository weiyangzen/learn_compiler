# Research: sources/gcc/libgomp/testsuite/libgomp.oacc-c-c++-common/loop-gwv-1.c

## Purpose
Exercises OpenACC loop partitioning behavior and validates how gangs, workers, vectors, or reductions are assigned. The test turns hardware-partition identifiers into observable integers so loop scheduling decisions become directly checkable from host code.

## Important APIs and Data Structures
OpenACC directives used here: `#pragma acc parallel num_gangs(NG) num_workers(NW) vector_length(VL)`, `#pragma acc loop gang worker vector`.
OpenACC runtime calls `acc_on_device`.
Key compile-time constants/macros: `N`, `NG`, `NW`, `VL`.

## Control Flow
The file defines helper routines `copy`, `chunk_size`, `printf`, and `main` drives the end-to-end test sequence. The test records gang/worker/vector coordinates with `__builtin_goacc_parlevel_id`, stores or sums them, and compares the observed layout with a host-computed expectation.

## Dependencies
Direct includes: `<stdio.h>`, `<openacc.h>`, `<gomp-constants.h>`. Loop-layout tests depend on `gomp-constants.h` for `GOMP_DIM_GANG`, `GOMP_DIM_WORKER`, and `GOMP_DIM_VECTOR`.

## Integration Points
The test sits at the compiler/runtime boundary: the compiler must assign loop partitioning as requested, and the runtime must expose the resulting gang/worker/vector ids consistently. Radeon/GCN special cases acknowledge backend-specific worker or vector limitations.

## Risks
Expected coordinates assume a specific partitioning policy; backend-specific caps such as reduced worker counts or disabled vector partitioning can legitimately change the observed layout if guards are wrong.

## Test/Build Signals
Extra compile/offload options: `-fopt-info-note-omp`, `--param=openacc-privatization=noisy`, `-foffload=-fopt-info-note-omp`, `-foffload=--param=openacc-privatization=noisy`. Compiler-side notes, warnings, or optimization markers are part of the test oracle, not just the runtime result.

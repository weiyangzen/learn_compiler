# Research: sources/gcc/libgomp/testsuite/libgomp.oacc-c-c++-common/loop-red-gwv-1.c

## Purpose
Exercises OpenACC loop partitioning behavior and validates how gangs, workers, vectors, or reductions are assigned. Instead of validating a mathematical reduction alone, it validates the combination of reduction semantics with a specific loop-partitioning shape.

## Important APIs and Data Structures
OpenACC directives used here: `#pragma acc parallel num_gangs(NG) num_workers(NW) vector_length(VL)`, `#pragma acc loop gang worker vector reduction(+:t)`.
OpenACC runtime calls `acc_on_device`.
Key compile-time constants/macros: `N`, `NG`, `NW`, `VL`.

## Control Flow
The file defines helper routines `copy`, `chunk_size`, `printf`, and `main` drives the end-to-end test sequence. The OpenACC region performs a reduction over an explicitly partitioned loop, and host code reconstructs the expected contribution pattern to catch partitioning or reduction mistakes.

## Dependencies
Direct includes: `<stdio.h>`, `<openacc.h>`, `<gomp-constants.h>`. Loop-layout tests depend on `gomp-constants.h` for `GOMP_DIM_GANG`, `GOMP_DIM_WORKER`, and `GOMP_DIM_VECTOR`.

## Integration Points
The test sits at the compiler/runtime boundary: loop partitioning and reduction lowering must agree on ownership and accumulation semantics. Radeon/GCN special cases acknowledge backend-specific worker or vector limitations.

## Risks
Expected coordinates assume a specific partitioning policy; backend-specific caps such as reduced worker counts or disabled vector partitioning can legitimately change the observed layout if guards are wrong.

## Test/Build Signals
Extra compile/offload options: `-fopt-info-note-omp`, `--param=openacc-privatization=noisy`, `-foffload=-fopt-info-note-omp`, `-foffload=--param=openacc-privatization=noisy`. Compiler-side notes, warnings, or optimization markers are part of the test oracle, not just the runtime result.

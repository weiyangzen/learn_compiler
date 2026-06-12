# Research: sources/gcc/libgomp/testsuite/libgomp.c/lib-1.c

## Purpose

Exercises the public libgomp/OpenMP runtime API directly, without focusing on a specific pragma example. The file checks lock operations, timing APIs, thread/team queries, or nested/runtime settings and aborts when the runtime contract is violated.

## Important APIs/Data Structures
- Primary OpenMP constructs: `parallel`, `master`
- OpenMP APIs used: `omp_lock_t`, `omp_nest_lock_t`, `omp_get_wtime`, `omp_init_lock`, `omp_set_lock`, `omp_test_lock`, `omp_unset_lock`, `omp_destroy_lock`, `omp_init_nest_lock`, `omp_test_nest_lock`

## Control Flow
- `main` contains the core scenario directly, sets up inputs/runtime state, executes the OpenMP construct under test, and aborts if any postcondition fails.

## Dependencies
- Headers: `<stdlib.h>`, `<omp.h>`
- Testsuite gating/options: `/* { dg-additional-options "-Wno-deprecated-openmp" } */`

## Integration Points
- Integrated into the GCC `libgomp.c` testsuite; success depends on the compiler lowering the source construct into the expected libgomp/runtime behavior.

## Risks
- Most failures collapse to `abort`, so diagnosing regressions requires correlating the failing assertion with the surrounding pragma or runtime call sequence.

## Test/Build Signals
- Runtime checks also use `abort`/`__builtin_abort` for fast failure on incorrect values, ordering, or thread/runtime state.

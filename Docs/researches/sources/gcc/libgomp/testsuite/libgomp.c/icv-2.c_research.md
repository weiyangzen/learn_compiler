# Research: sources/gcc/libgomp/testsuite/libgomp.c/icv-2.c

## Purpose

Tests internal control variable behavior in the OpenMP runtime, such as dynamic-thread settings, nested-parallel settings, and thread-count inheritance across regions or tasks. The test aborts on any visible mismatch between the API contract and runtime state.

## Important APIs/Data Structures
- Top-level state: pthread_barrier_t bar;
- Primary OpenMP constructs: `parallel`
- OpenMP APIs used: `omp_set_num_threads`, `omp_set_dynamic`, `omp_get_max_threads`, `omp_get_thread_num`
- Local compile-time constants/macros: `#define _GNU_SOURCE 1`

## Control Flow
- `main` orchestrates the test by calling: `tf`.
- Helper routines or outlined test kernels: `tf`.

## Dependencies
- Headers: `<pthread.h>`, `<omp.h>`, `<stdio.h>`, `<stdlib.h>`

## Integration Points
- Integrated into the GCC `libgomp.c` testsuite; success depends on the compiler lowering the source construct into the expected libgomp/runtime behavior.

## Risks
- Most failures collapse to `abort`, so diagnosing regressions requires correlating the failing assertion with the surrounding pragma or runtime call sequence.
- The file is sensitive to subtle ordering/runtime-state regressions that may only appear under certain schedules, thread counts, or optimization levels.

## Test/Build Signals
- Mode: `/* { dg-do run { target *-*-linux* *-*-gnu* *-*-freebsd* } } */`
- Runtime checks also use `abort`/`__builtin_abort` for fast failure on incorrect values, ordering, or thread/runtime state.

# Research: sources/gcc/libgomp/testsuite/libgomp.c/sort-1.c

## Purpose
Test and benchmark of a couple of parallel sorting algorithms.. In practice the file exercises single-region winner selection and barrier behavior, parallel-team creation and clause semantics, task execution ordering and dependency handling with direct value checks or process termination on mismatch.

## Important APIs/Data Structures
- OpenMP runtime calls used directly: `omp_get_wtime`, `omp_init_lock`, `omp_get_thread_num`, `omp_get_num_threads`, `omp_set_lock`, `omp_unset_lock`, `omp_destroy_lock`, `omp_set_nested`, `omp_set_dynamic`.
- Primary directives: `#pragma omp parallel firstprivate (array, count)`, `#pragma omp atomic`, `#pragma omp parallel num_threads (2) firstprivate (array, lo, hi, mid, num_threads, busy)`, `#pragma omp atomic`, `#pragma omp parallel`, `#pragma omp single nowait`, `#pragma omp task`, `#pragma omp parallel`.
- State carriers in the test body: structs `int_pair`, `int_pair_stack`; arrays/buffers `array`, `arr`, `argv`, `unsorted`; top-level state `int failures;`.
- Compiler builtins participate in the oracle: `__builtin_ia32_pause`.
- Supporting library calls: `printf`, `strtoul`, `memcpy`.

## Control Flow
- Top-level function definitions in source order: `verify`, `insertsort`, `init_int_pair_stack`, `push_int_pair_stack`, `pop_int_pair_stack`, `size_int_pair_stack`, `busy_wait`, `swap`, `choose_pivot`, `partition`, `sort1`, `sort2_1`, `sort2`, `sort3_1`, `sort3`, `main`.
- `main` acts as the driver: it initializes state, enters the OpenMP construct under test directly or through helpers, then validates observable results before returning.
- Helper routines isolate the construct being tested so the final oracle can compare the post-region state against a simple expected value sequence.
- OpenMP execution path: `#pragma omp parallel firstprivate (array, count)` -> `#pragma omp atomic` -> `#pragma omp parallel num_threads (2) firstprivate (array, lo, hi, mid, num_threads, busy)` -> `#pragma omp atomic` -> `#pragma omp parallel` -> `#pragma omp single nowait`.
- Failure handling is immediate: mismatches call `abort`, emit a diagnostic before aborting, or return a nonzero status so the testsuite can flag the regression without extra harness logic.

## Dependencies
- Headers: `<limits.h>`, `<omp.h>`, `<stdbool.h>`, `<stdio.h>`, `<stdlib.h>`, `<string.h>`.
- Runtime entry points: `omp_get_wtime`, `omp_init_lock`, `omp_get_thread_num`, `omp_get_num_threads`, `omp_set_lock`, `omp_unset_lock`, `omp_destroy_lock`, `omp_set_nested`.
- Library helpers: `printf`, `strtoul`, `memcpy`.
- DejaGnu harness directives constrain execution/build mode: `/* { dg-additional-options "-Wno-deprecated-declarations" } */`.

## Integration Points
- libgomp-facing coverage: team creation, data-sharing clauses, and barrier behavior; task creation, dependency ordering, or priority semantics; single-region winner selection and implied synchronization; atomic update or read/modify/write semantics; nested parallelism runtime configuration.

## Risks
- Task-based checks are exposed to scheduler timing and dependency resolution bugs, especially when correctness relies on a precise completion order.
- The oracle depends on exact OpenMP synchronization semantics, so removing an implicit barrier or changing winner selection would silently break the expectation.
- Extra compile options are part of the reproducer, so a toolchain change that ignores or reinterprets them can mask the original regression.

## Test/Build Signals
- Harness directives present: `/* { dg-additional-options "-Wno-deprecated-declarations" } */`.
- The runtime oracle is embedded in `verify`, `insertsort`, `init_int_pair_stack`, `push_int_pair_stack`, primarily through `abort`, diagnostic prints, or nonzero returns.
- Key OpenMP directives under test: `#pragma omp parallel firstprivate (array, count)`, `#pragma omp atomic`, `#pragma omp parallel num_threads (2) firstprivate (array, lo, hi, mid, num_threads, busy)`, `#pragma omp atomic`, `#pragma omp parallel`, `#pragma omp single nowait`, `#pragma omp task`, `#pragma omp parallel`.

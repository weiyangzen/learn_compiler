# Research: sources/gcc/libgomp/testsuite/libgomp.c/nested-3.c

## Purpose

Validates nested parallelism controls and deprecated nested-runtime APIs. The file inspects how `omp_set_nested`, dynamic settings, and nested regions affect team creation and the observable thread metadata.

## Important APIs/Data Structures
- Primary OpenMP constructs: `parallel`, `atomic`
- OpenMP APIs used: `omp_set_nested`, `omp_set_dynamic`, `omp_in_parallel`, `omp_get_level`, `omp_get_ancestor_thread_num`, `omp_get_team_size`, `omp_get_active_level`, `omp_get_thread_num`, `omp_get_num_threads`

## Control Flow
- `main` contains the core scenario directly, sets up inputs/runtime state, executes the OpenMP construct under test, and aborts if any postcondition fails.

## Dependencies
- Headers: `<omp.h>`, `<stdlib.h>`, `<string.h>`
- Testsuite gating/options: `/* { dg-additional-options "-Wno-deprecated-declarations" } */`

## Integration Points
- Integrated into the GCC `libgomp.c` testsuite; success depends on the compiler lowering the source construct into the expected libgomp/runtime behavior.

## Risks
- Most failures collapse to `abort`, so diagnosing regressions requires correlating the failing assertion with the surrounding pragma or runtime call sequence.
- The file is sensitive to subtle ordering/runtime-state regressions that may only appear under certain schedules, thread counts, or optimization levels.

## Test/Build Signals
- Runtime checks also use `abort`/`__builtin_abort` for fast failure on incorrect values, ordering, or thread/runtime state.

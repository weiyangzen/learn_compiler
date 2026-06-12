# Research: sources/gcc/libgomp/testsuite/libgomp.c/lib-2.c

## Purpose

Exercises the public libgomp/OpenMP runtime API directly, without focusing on a specific pragma example. The file checks lock operations, timing APIs, thread/team queries, or nested/runtime settings and aborts when the runtime contract is violated.

## Important APIs/Data Structures
- OpenMP APIs used: `omp_sched_t`, `omp_set_schedule`, `omp_sched_static`, `omp_get_schedule`, `omp_sched_guided`, `omp_get_thread_limit`, `omp_set_max_active_levels`, `omp_get_max_active_levels`, `omp_get_supported_active_levels`

## Control Flow
- `main` contains the core scenario directly, sets up inputs/runtime state, executes the OpenMP construct under test, and aborts if any postcondition fails.

## Dependencies
- Headers: `<stdlib.h>`, `<omp.h>`

## Integration Points
- Integrated into the GCC `libgomp.c` testsuite; success depends on the compiler lowering the source construct into the expected libgomp/runtime behavior.

## Risks
- Most failures collapse to `abort`, so diagnosing regressions requires correlating the failing assertion with the surrounding pragma or runtime call sequence.

## Test/Build Signals
- Runtime checks also use `abort`/`__builtin_abort` for fast failure on incorrect values, ordering, or thread/runtime state.

# Research: sources/gcc/libgomp/testsuite/libgomp.c/loop-12.c

## Purpose

Exercises low-level libgomp loop scheduling entry points such as `GOMP_loop_*` and `GOMP_parallel_loop_*`. The file validates that the runtime covers exactly the intended iteration set for the chosen bounds, increment, and schedule, which protects compiler-lowering and runtime scheduling integration.

## Important APIs/Data Structures
- Top-level state: int arr[6 * 5];
- Primary OpenMP constructs: `atomic`, `parallel`, `for`
- OpenMP APIs used: `omp_set_schedule`, `omp_sched_static`, `omp_sched_dynamic`, `omp_sched_guided`
- Local compile-time constants/macros: `#define LLONG_MAX __LONG_LONG_MAX__`, `#define ULLONG_MAX (LLONG_MAX * 2ULL + 1)`, `#define INT_MAX __INT_MAX__`, `#define check(var, val, loopidx, idx) \`, `#define test(loopidx, count) \`

## Control Flow
- `main` orchestrates the test by calling: `test1` -> `test2` -> `test3` -> `test4` -> `test5`.
- Helper routines or outlined test kernels: `set`, `test1`, `test2`, `test3`, `test4`, `test5`.
- The execution path is pragma-driven: 30 OpenMP loop/task/offload region(s) shape the observable behavior and are the main control-flow edges the test is validating.

## Dependencies
- Headers: `<omp.h>`

## Integration Points
- Integrated into the GCC `libgomp.c` testsuite; success depends on the compiler lowering the source construct into the expected libgomp/runtime behavior.
- By calling `GOMP_loop_*` directly, the file sits at the same boundary the compiler-generated outlined loops use, which makes it a direct integration test for loop partitioning APIs.

## Risks
- Most failures collapse to `abort`, so diagnosing regressions requires correlating the failing assertion with the surrounding pragma or runtime call sequence.
- The file is sensitive to subtle ordering/runtime-state regressions that may only appear under certain schedules, thread counts, or optimization levels.

## Test/Build Signals
- Mode: `/* { dg-do run } */`
- Runtime checks also use `abort`/`__builtin_abort` for fast failure on incorrect values, ordering, or thread/runtime state.

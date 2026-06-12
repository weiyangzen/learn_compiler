# Research: sources/gcc/libgomp/testsuite/libgomp.c/loop-1.c

## Purpose

Exercises low-level libgomp loop scheduling entry points such as `GOMP_loop_*` and `GOMP_parallel_loop_*`. The file validates that the runtime covers exactly the intended iteration set for the chosen bounds, increment, and schedule, which protects compiler-lowering and runtime scheduling integration.

## Important APIs/Data Structures
- Top-level state: static int S, E, INCR, CHUNK, NTHR;; static int data[N];
- OpenMP APIs used: `omp_get_thread_num`, `omp_set_dynamic`
- Backend/runtime symbols: `GOMP_loop_`, `GOMP_loop_end`, `GOMP_parallel_start`, `GOMP_parallel_end`, `GOMP_loop_end_nowait`, `GOMP_parallel_loop_`
- Local compile-time constants/macros: `#define N 10000`, `#define TMPL_1(sched)						\`, `#define TMPL_2(sched)					\`

## Control Flow
- `main` orchestrates the test by calling: `test`.
- Helper routines or outlined test kernels: `clean_data`, `test_data`, `set_data`, `test`.

## Dependencies
- Headers: `<omp.h>`, `<string.h>`, `<assert.h>`, `"libgomp_g.h"`
- Testsuite gating/options: `/* { dg-require-effective-target sync_int_long } */`
- This file depends on libgomp internal test hooks via `libgomp_g.h`, so it is validating the runtime entry points directly rather than only source-level pragmas.

## Integration Points
- Integrated into the GCC `libgomp.c` testsuite; success depends on the compiler lowering the source construct into the expected libgomp/runtime behavior.
- By calling `GOMP_loop_*` directly, the file sits at the same boundary the compiler-generated outlined loops use, which makes it a direct integration test for loop partitioning APIs.

## Risks
- The file is sensitive to subtle ordering/runtime-state regressions that may only appear under certain schedules, thread counts, or optimization levels.

## Test/Build Signals
- Runtime checks use `assert`, which means the intended signal is a precise API/property mismatch rather than silent numerical drift.
- Build signal: successful compilation must expose libgomp internal scheduling entry points referenced through `libgomp_g.h`.

# Research: sources/gcc/libgomp/testsuite/libgomp.c/examples-4/async_target-2.c

## Purpose

Exercises asynchronous offload from the OpenMP examples suite. The file pipelines host work and `target` execution with tasks or chunked launches, then compares device-computed data against a serial reference to catch synchronization or mapping regressions.

## Important APIs/Data Structures
- Primary OpenMP constructs: `declare`, `end`, `task`, `target`, `parallel`, `taskwait`
- OpenMP APIs used: `omp_is_initial_device`
- Local compile-time constants/macros: `#define EPS 0.00001`, `#define N 10000`

## Control Flow
- `main` orchestrates the test by calling: `vec_mult_ref` -> `vec_mult` -> `check`.
- Helper routines or outlined test kernels: `init`, `vec_mult_ref`, `vec_mult`, `check`.
- The execution path is pragma-driven: 8 OpenMP loop/task/offload region(s) shape the observable behavior and are the main control-flow edges the test is validating.

## Dependencies
- Headers: `<omp.h>`, `<stdlib.h>`
- Testsuite gating/options: `/* { dg-require-effective-target offload_device_nonshared_as } */`; `/* { dg-additional-options -Wno-deprecated-openmp } */`

## Integration Points
- Integrated into the GCC `libgomp.c` testsuite; success depends on the compiler lowering the source construct into the expected libgomp/runtime behavior.
- Touches the host/offload integration boundary, so it exercises front-end parsing, middle-end lowering, libgomp runtime setup, and an available offload plugin when the effective-target requirements are met.

## Risks
- Most failures collapse to `abort`, so diagnosing regressions requires correlating the failing assertion with the surrounding pragma or runtime call sequence.
- Behavior is target-dependent; unsupported or partially configured offload environments can change whether the file runs, links only, or relies on fallback declarations.

## Test/Build Signals
- Mode: `/* { dg-do run } */`
- Runtime checks also use `abort`/`__builtin_abort` for fast failure on incorrect values, ordering, or thread/runtime state.

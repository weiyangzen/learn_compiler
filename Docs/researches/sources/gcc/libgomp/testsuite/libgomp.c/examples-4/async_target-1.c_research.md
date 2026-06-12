# Research: sources/gcc/libgomp/testsuite/libgomp.c/examples-4/async_target-1.c

## Purpose

Exercises asynchronous offload from the OpenMP examples suite. The file pipelines host work and `target` execution with tasks or chunked launches, then compares device-computed data against a serial reference to catch synchronization or mapping regressions.

## Important APIs/Data Structures
- Top-level state: float Y[N];; float Z[N];
- Primary OpenMP constructs: `declare`, `end`, `task`, `target`, `parallel`, `taskwait`
- Local compile-time constants/macros: `#define EPS 0.00001`, `#define N 100000`

## Control Flow
- `main` orchestrates the test by calling: `init` -> `pipedF_ref` -> `pipedF` -> `check`.
- Helper routines or outlined test kernels: `F`, `pipedF_ref`, `pipedF`, `init`, `check`.
- The execution path is pragma-driven: 6 OpenMP loop/task/offload region(s) shape the observable behavior and are the main control-flow edges the test is validating.

## Dependencies
- Headers: `<stdlib.h>`
- Testsuite gating/options: `/* { dg-additional-options "-DCHUNKSZ=5000" { target { ! run_expensive_tests } } } */`; `/* { dg-additional-options "-DCHUNKSZ=1000" { target run_expensive_tests } } */`; `// { dg-additional-options "-Wno-deprecated-openmp" }`

## Integration Points
- Integrated into the GCC `libgomp.c` testsuite; success depends on the compiler lowering the source construct into the expected libgomp/runtime behavior.
- Touches the host/offload integration boundary, so it exercises front-end parsing, middle-end lowering, libgomp runtime setup, and an available offload plugin when the effective-target requirements are met.

## Risks
- Most failures collapse to `abort`, so diagnosing regressions requires correlating the failing assertion with the surrounding pragma or runtime call sequence.
- Behavior is target-dependent; unsupported or partially configured offload environments can change whether the file runs, links only, or relies on fallback declarations.

## Test/Build Signals
- Mode: `/* { dg-do run } */`
- Runtime checks also use `abort`/`__builtin_abort` for fast failure on incorrect values, ordering, or thread/runtime state.

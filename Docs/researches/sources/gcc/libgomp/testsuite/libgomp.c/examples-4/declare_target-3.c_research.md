# Research: sources/gcc/libgomp/testsuite/libgomp.c/examples-4/declare_target-3.c

## Purpose

Checks `#pragma omp declare target` handling for functions and global data used by offloaded code. The file verifies that entities marked for device availability can be called or referenced from a `target` region and still agree with the host reference path.

## Important APIs/Data Structures
- Top-level state: float p1[N], p2[N], v1[N], v2[N];
- Primary OpenMP constructs: `declare`, `end`, `target`, `parallel`
- Local compile-time constants/macros: `#define EPS 0.000001`, `#define N 100000`

## Control Flow
- `main` orchestrates the test by calling: `init` -> `vec_mult_ref` -> `vec_mult` -> `check`.
- Helper routines or outlined test kernels: `init`, `check`, `vec_mult_ref`, `vec_mult`.
- The execution path is pragma-driven: 6 OpenMP loop/task/offload region(s) shape the observable behavior and are the main control-flow edges the test is validating.

## Dependencies
- Headers: `<stdlib.h>`
- Testsuite gating/options: `// { dg-additional-options "-Wno-deprecated-openmp" }`

## Integration Points
- Integrated into the GCC `libgomp.c` testsuite; success depends on the compiler lowering the source construct into the expected libgomp/runtime behavior.
- Touches the host/offload integration boundary, so it exercises front-end parsing, middle-end lowering, libgomp runtime setup, and an available offload plugin when the effective-target requirements are met.

## Risks
- Most failures collapse to `abort`, so diagnosing regressions requires correlating the failing assertion with the surrounding pragma or runtime call sequence.
- Behavior is target-dependent; unsupported or partially configured offload environments can change whether the file runs, links only, or relies on fallback declarations.

## Test/Build Signals
- Mode: `/* { dg-do run } */`
- Runtime checks also use `abort`/`__builtin_abort` for fast failure on incorrect values, ordering, or thread/runtime state.

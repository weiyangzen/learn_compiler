# Research: sources/gcc/libgomp/testsuite/libgomp.c/examples-4/target_data-6.c

## Purpose

Exercises `target data` lifetime management and nested offload behavior. The test keeps mappings alive across regions, may combine threshold-based `if` clauses with nested `target` constructs, and validates that data visibility and device residency behave as expected.

## Important APIs/Data Structures
- Top-level state: const int MAX = 1800;
- Primary OpenMP constructs: `target`, `parallel`
- OpenMP APIs used: `omp_is_initial_device`
- Local compile-time constants/macros: `#define EPS 0.000001`, `#define THRESHOLD 1000`

## Control Flow
- `main` orchestrates the test by calling: `vec_mult_ref` -> `vec_mult` -> `check`.
- Helper routines or outlined test kernels: `check`, `init`, `init_again`, `vec_mult_ref`, `vec_mult`.
- The execution path is pragma-driven: 5 OpenMP loop/task/offload region(s) shape the observable behavior and are the main control-flow edges the test is validating.

## Dependencies
- Headers: `<stdlib.h>`, `<omp.h>`
- Testsuite gating/options: `/* { dg-require-effective-target offload_device_nonshared_as } */`

## Integration Points
- Integrated into the GCC `libgomp.c` testsuite; success depends on the compiler lowering the source construct into the expected libgomp/runtime behavior.
- Touches the host/offload integration boundary, so it exercises front-end parsing, middle-end lowering, libgomp runtime setup, and an available offload plugin when the effective-target requirements are met.

## Risks
- Most failures collapse to `abort`, so diagnosing regressions requires correlating the failing assertion with the surrounding pragma or runtime call sequence.
- Behavior is target-dependent; unsupported or partially configured offload environments can change whether the file runs, links only, or relies on fallback declarations.

## Test/Build Signals
- Mode: `/* { dg-do run } */`
- Runtime checks also use `abort`/`__builtin_abort` for fast failure on incorrect values, ordering, or thread/runtime state.

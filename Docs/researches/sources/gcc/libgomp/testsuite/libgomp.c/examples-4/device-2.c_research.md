# Research: sources/gcc/libgomp/testsuite/libgomp.c/examples-4/device-2.c

## Purpose

Focuses on device-selection and host-vs-device execution behavior in example code. The test typically couples `target` execution with `omp_is_initial_device`, device clauses, or device queries to make sure offload placement matches the requested semantics.

## Important APIs/Data Structures
- Primary OpenMP constructs: `parallel`, `target`
- OpenMP APIs used: `omp_get_num_devices`, `omp_is_initial_device`
- Local compile-time constants/macros: `#define N 10`

## Control Flow
- `main` contains the core scenario directly, sets up inputs/runtime state, executes the OpenMP construct under test, and aborts if any postcondition fails.
- The execution path is pragma-driven: 2 OpenMP loop/task/offload region(s) shape the observable behavior and are the main control-flow edges the test is validating.

## Dependencies
- Headers: `<omp.h>`, `<stdlib.h>`
- Testsuite gating/options: `/* { dg-require-effective-target offload_device } */`

## Integration Points
- Integrated into the GCC `libgomp.c` testsuite; success depends on the compiler lowering the source construct into the expected libgomp/runtime behavior.
- Touches the host/offload integration boundary, so it exercises front-end parsing, middle-end lowering, libgomp runtime setup, and an available offload plugin when the effective-target requirements are met.

## Risks
- Most failures collapse to `abort`, so diagnosing regressions requires correlating the failing assertion with the surrounding pragma or runtime call sequence.
- Behavior is target-dependent; unsupported or partially configured offload environments can change whether the file runs, links only, or relies on fallback declarations.

## Test/Build Signals
- Mode: `/* { dg-do run } */`
- Runtime checks also use `abort`/`__builtin_abort` for fast failure on incorrect values, ordering, or thread/runtime state.

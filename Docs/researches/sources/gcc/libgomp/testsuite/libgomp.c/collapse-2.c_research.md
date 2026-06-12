# Research: sources/gcc/libgomp/testsuite/libgomp.c/collapse-2.c

## Purpose
Checks `collapse(...)` lowering across nested loops by filling multidimensional arrays in parallel and validating the resulting iteration-to-data mapping.

## Important APIs/Data Structures
Important APIs include omp_get_num_threads, omp_get_thread_num. Principal OpenMP constructs are parallel for num_threads (8) collapse(3) schedule(static, 9) reduction(+:l) firstprivate(f). Notable dependencies visible at the source level are stdlib.h, omp.h.

## Control Flow
Control flow uses nested loops whose logical iteration space is collapsed by OpenMP. The test fills data in parallel, then runs a second validating nest and reduces a failure flag back to `main`.

## Dependencies
Source-level includes: stdlib.h, omp.h. Harness directives request: do run.

## Integration Points
The file acts as a focused regression point inside the libgomp testsuite, tying together directive parsing, generated code, and runtime semantics for the named OpenMP feature.

## Risks
The main risk is narrow coverage: this file exercises a very specific execution shape, so nearby regressions may escape if they do not affect the chosen values, schedule, or target configuration.

## Test/Build Signals
Harness/build directives: do run. Runtime validation is mostly inline through `abort`, `__builtin_abort`, or `assert`, so any semantic mismatch terminates the test immediately.

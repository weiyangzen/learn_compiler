# Research: sources/gcc/libgomp/testsuite/libgomp.c/cancel-parallel-2.c

## Purpose
Exercises OpenMP cancellation semantics under the runtime setting `OMP_CANCELLATION=true`, checking whether region-local cancellation behavior matches the API and directive contract.

## Important APIs/Data Structures
Important APIs include omp_get_cancellation, omp_get_thread_num. Principal OpenMP constructs are parallel firstprivate(x) num_threads (32); cancel parallel; task; task; task; cancellation point parallel; ... . Notable dependencies visible at the source level are stdlib.h, unistd.h, omp.h.

## Control Flow
Each file enters a cancellable region, issues `cancel` or `cancellation point` directives under controlled conditions, and uses shared flags or `omp_get_cancellation` to verify the expected behavior.

## Dependencies
Source-level includes: stdlib.h, unistd.h, omp.h. Harness directives request: do run; set-target-env-var OMP_CANCELLATION "true".

## Integration Points
The file acts as a focused regression point inside the libgomp testsuite, tying together directive parsing, generated code, and runtime semantics for the named OpenMP feature.

## Risks
The main risk is narrow coverage: this file exercises a very specific execution shape, so nearby regressions may escape if they do not affect the chosen values, schedule, or target configuration.

## Test/Build Signals
Harness/build directives: do run; set-target-env-var OMP_CANCELLATION "true". Runtime validation is mostly inline through `abort`, `__builtin_abort`, or `assert`, so any semantic mismatch terminates the test immediately.

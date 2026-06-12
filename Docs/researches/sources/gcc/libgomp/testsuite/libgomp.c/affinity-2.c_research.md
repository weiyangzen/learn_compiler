# Research: sources/gcc/libgomp/testsuite/libgomp.c/affinity-2.c

## Purpose
Checks the runtime place-partition APIs against configured `OMP_PROC_BIND`, `OMP_PLACES`, and `OMP_NUM_THREADS`, validating what each thread sees as its place set.

## Important APIs/Data Structures
Important APIs include omp_get_num_places, omp_get_num_threads, omp_get_partition_num_places, omp_get_partition_place_nums, omp_get_place_num, omp_get_place_num_procs, omp_get_place_proc_ids, omp_get_thread_num, omp_set_nested. Principal OpenMP constructs are parallel; parallel. Notable dependencies visible at the source level are omp.h, stdlib.h, stdio.h.

## Control Flow
The file is driven by get_buf, print_place, print_place_var, main. `main` or the top-level helper sets up test state, enters the OpenMP construct under test, and validates the final state with `abort`, `assert`, or expected diagnostics.

## Dependencies
Source-level includes: omp.h, stdlib.h, stdio.h. Harness directives request: do run; set-target-env-var OMP_PROC_BIND "spread,close"; set-target-env-var OMP_NUM_THREADS "2"; additional-options "-Wno-deprecated-declarations".

## Integration Points
The file acts as a focused regression point inside the libgomp testsuite, tying together directive parsing, generated code, and runtime semantics for the named OpenMP feature.

## Risks
Affinity outcomes vary with host topology and OS support. The test already contains many guards, but environment leakage or unusual CPU layouts can still create false negatives or reduced coverage.

## Test/Build Signals
Harness/build directives: do run; set-target-env-var OMP_PROC_BIND "spread,close"; set-target-env-var OMP_NUM_THREADS "2"; additional-options "-Wno-deprecated-declarations".

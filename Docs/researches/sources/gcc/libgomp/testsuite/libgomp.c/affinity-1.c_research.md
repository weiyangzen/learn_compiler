# Research: sources/gcc/libgomp/testsuite/libgomp.c/affinity-1.c

## Purpose
Exhaustively tests OpenMP place and proc-bind handling, including Linux affinity observation, nested `proc_bind` modes, and forked sub-runs across many `OMP_PLACES` strings.

## Important APIs/Data Structures
Important structures are `struct place` and `struct places`, which encode expected CPU place shapes against the parsed `OMP_PLACES` string. Principal OpenMP constructs are parallel if (0); parallel if (0); parallel if (0); parallel if (0) proc_bind (spread); parallel if (0) proc_bind (master); parallel if (0); ... . Notable dependencies visible at the source level are config.h, omp.h, stdio.h, stdlib.h, string.h, unistd.h, signal.h, sys/wait.h.

## Control Flow
The file is driven by pthread_getaffinity_np, print_affinity, main. `main` or the top-level helper sets up test state, enters the OpenMP construct under test, and validates the final state with `abort`, `assert`, or expected diagnostics.

## Dependencies
Source-level includes: config.h, omp.h, stdio.h, stdlib.h, string.h, unistd.h, signal.h, sys/wait.h, sched.h, pthread.h. Harness directives request: do run; set-target-env-var OMP_PROC_BIND "false". Behavior also depends on Linux affinity APIs, optional `pthread_getaffinity_np` interposition, and environment variables such as `OMP_PROC_BIND`, `OMP_PLACES`, and `GOMP_AFFINITY`.

## Integration Points
The file acts as a focused regression point inside the libgomp testsuite, tying together directive parsing, generated code, and runtime semantics for the named OpenMP feature.

## Risks
Affinity outcomes vary with host topology and OS support. The test already contains many guards, but environment leakage or unusual CPU layouts can still create false negatives or reduced coverage.

## Test/Build Signals
Harness/build directives: do run; set-target-env-var OMP_PROC_BIND "false". Runtime validation is mostly inline through `abort`, `__builtin_abort`, or `assert`, so any semantic mismatch terminates the test immediately.

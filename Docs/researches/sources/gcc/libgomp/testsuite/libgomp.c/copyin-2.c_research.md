# Research: sources/gcc/libgomp/testsuite/libgomp.c/copyin-2.c

## Purpose
Validates `threadprivate` state propagation via `copyin`, ensuring initial thread values seed worker threads and later regions preserve per-thread updates.

## Important APIs/Data Structures
The central data structure is the `threadprivate` global object, sometimes scalar and sometimes struct-typed, used to observe copy-in and persistence across regions. Principal OpenMP constructs are threadprivate (thr); parallel copyin (thr) reduction (||:l); parallel reduction (||:l). Notable dependencies visible at the source level are omp.h, stdlib.h.

## Control Flow
`main` configures a fixed team size, enters a first parallel region with `copyin` to clone the master threadprivate state, mutates the per-thread copy, and then enters a second region that checks each thread preserved its earlier private value.

## Dependencies
Source-level includes: omp.h, stdlib.h. Harness directives request: do run; require-effective-target tls_runtime.

## Integration Points
The file acts as a focused regression point inside the libgomp testsuite, tying together directive parsing, generated code, and runtime semantics for the named OpenMP feature.

## Risks
The main risk is narrow coverage: this file exercises a very specific execution shape, so nearby regressions may escape if they do not affect the chosen values, schedule, or target configuration.

## Test/Build Signals
Harness/build directives: do run; require-effective-target tls_runtime. Runtime validation is mostly inline through `abort`, `__builtin_abort`, or `assert`, so any semantic mismatch terminates the test immediately.

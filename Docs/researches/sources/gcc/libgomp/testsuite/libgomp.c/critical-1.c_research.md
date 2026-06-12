# Research: sources/gcc/libgomp/testsuite/libgomp.c/critical-1.c

## Purpose
Uses low-level `GOMP_critical_start/end` around a volatile flag to prove the runtime serializes critical regions.

## Important APIs/Data Structures
The file uses the low-level `libgomp_g.h` entry points and simple shared state (`stamps` or `test`) to observe runtime synchronization directly. This file relies more on runtime/library calls or harness directives than on explicit `#pragma omp` syntax in the body. Notable dependencies visible at the source level are omp.h, sys/time.h, unistd.h, assert.h, libgomp_g.h.

## Control Flow
Each participant enters a low-level critical section, flips a shared sentinel, sleeps briefly to widen overlap windows, and clears the sentinel before leaving. Any overlap triggers an assertion failure.

## Dependencies
Source-level includes: omp.h, sys/time.h, unistd.h, assert.h, libgomp_g.h. Harness directives request: require-effective-target sync_int_long. The check depends directly on internal `GOMP_*` entry points exposed by `libgomp_g.h`, not just the public pragma interface.

## Integration Points
The file acts as a focused regression point inside the libgomp testsuite, tying together directive parsing, generated code, and runtime semantics for the named OpenMP feature.

## Risks
The timing-based overlap windows are short. They usually suffice for regressions, but very slow or very fast environments may reduce how strongly they stress the synchronization primitive.

## Test/Build Signals
Harness/build directives: require-effective-target sync_int_long. Runtime validation is mostly inline through `abort`, `__builtin_abort`, or `assert`, so any semantic mismatch terminates the test immediately.

# Research: sources/gcc/libgomp/testsuite/libgomp.c/collapse-3.c

## Purpose
Checks `collapse(...)` lowering across nested loops by filling multidimensional arrays in parallel and validating the resulting iteration-to-data mapping.

## Important APIs/Data Structures
Principal OpenMP constructs are parallel for collapse(4 - 1) schedule(static, 4); parallel; for collapse(2) reduction(|:l). Notable dependencies visible at the source level are string.h, stdlib.h.

## Control Flow
Control flow uses nested loops whose logical iteration space is collapsed by OpenMP. The test fills data in parallel, then runs a second validating nest and reduces a failure flag back to `main`.

## Dependencies
Source-level includes: string.h, stdlib.h. Harness directives request: do run; additional-options "-std=gnu99".

## Integration Points
The file acts as a focused regression point inside the libgomp testsuite, tying together directive parsing, generated code, and runtime semantics for the named OpenMP feature.

## Risks
The main risk is narrow coverage: this file exercises a very specific execution shape, so nearby regressions may escape if they do not affect the chosen values, schedule, or target configuration.

## Test/Build Signals
Harness/build directives: do run; additional-options "-std=gnu99". Runtime validation is mostly inline through `abort`, `__builtin_abort`, or `assert`, so any semantic mismatch terminates the test immediately.

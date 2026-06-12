# Research: sources/gcc/libgomp/testsuite/libgomp.c/autopar-4.c

## Purpose
Validates GCC automatic loop parallelization rather than explicit pragmas: the file computes deterministic sums, while compile options select scheduling and chunk-size variants that must preserve results.

## Important APIs/Data Structures
The main data structures are deterministic numeric arrays; there are no explicit OpenMP APIs because the compiler is expected to inject libgomp calls automatically. This file relies more on runtime/library calls or harness directives than on explicit `#pragma omp` syntax in the body. Notable dependencies visible at the source level are autopar-1.c.

## Control Flow
Runtime flow is intentionally simple: `main` initializes arrays, calls one or more noinline kernels, and compares exact sums. The real subject under test is the compiler pass selected by `-ftree-parallelize-loops`.

## Dependencies
Source-level includes: autopar-1.c. Harness directives request: do run; additional-options "-ftree-parallelize-loops=4 -ffast-math --param parloops-schedule=dynamic --param parloops-chunk-size=100".

## Integration Points
These files integrate GCC middle-end automatic parallelization with libgomp runtime entry points without using explicit user pragmas. A pass or fail therefore says as much about compiler transformation as runtime execution.

## Risks
Because the source has no explicit pragmas, a pass does not prove a loop was parallelized; it proves only that any transformation chosen under the configured flags preserved semantics.

## Test/Build Signals
Harness/build directives: do run; additional-options "-ftree-parallelize-loops=4 -ffast-math --param parloops-schedule=dynamic --param parloops-chunk-size=100". The important build signal is the `-ftree-parallelize-loops` option family, with schedule and chunk parameters varied per file.

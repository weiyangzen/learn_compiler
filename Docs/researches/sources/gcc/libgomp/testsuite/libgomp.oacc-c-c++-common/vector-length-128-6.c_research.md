# Research: sources/gcc/libgomp/testsuite/libgomp.oacc-c-c++-common/vector-length-128-6.c

## Purpose
Checks precedence and reporting when `vector_length(128)` is explicit in source while the worker count is supplied through `GOMP_OPENACC_DIM=:2:`.

## Important APIs/Data Structures
Uses the standard array kernel with explicit `vector_length(128)` and nested worker/vector loops. The interesting signals are the mismatch between emitted metadata and effective runtime launch settings.

## Control Flow
`main` initializes data, runs the worker/vector kernel, and verifies results. The final directives assert that the tree dump shows `oacc function (1, 0, 128)` while debug output still reports an effective launch with `workers=2`.

## Dependencies
Depends on NVIDIA offloading, `GOMP_OPENACC_DIM=:2:`, `GOMP_DEBUG=1`, and offload-tree dumps. It exercises both compiler-side metadata emission and runtime-side environment override handling.

## Integration Points
This file is valuable because it distinguishes kernel metadata from runtime-selected launch geometry. It demonstrates that worker count may remain unspecified in the emitted function attributes yet still be injected by the runtime.

## Risks
The test encodes subtle expectations about division of responsibility between compiler and runtime, so internal policy changes may require coordinated updates. Arithmetic correctness alone would not prove those expectations.

## Test/Build Signals
Success requires correct results, a dump match for `oacc function (1, 0, 128)`, and debug output showing the runtime actually launched with `workers=2, vectors=128`.

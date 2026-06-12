# Research: sources/gcc/libgomp/testsuite/libgomp.oacc-c-c++-common/gang-static-1.c

## Purpose
These tests validate `gang(static:...)` scheduling semantics and, in the second variant, expose the actual gang IDs used at runtime.

## Important APIs/Data Structures
Local functions: `test`, `main`. Key OpenACC directives here are `#pragma acc parallel loop gang (static:*) num_gangs (10)`, `#pragma acc parallel loop gang (static:1) num_gangs (10)`, `#pragma acc parallel loop gang (static:5) num_gangs (10)`, `#pragma acc parallel loop gang (static:20) num_gangs (10)`. Direct includes in this file are `#include <assert.h>`.

## Control Flow
`main` runs four `parallel loop gang` kernels with different static chunk arguments and a helper `test` that compares the computed output against the input plus the chosen chunk-dependent offset.

## Dependencies
Compile-time dependencies are the listed headers `<assert.h>`.

## Integration Points
It primarily integrates with the explicit `parallel` execution path and its associated data-clause lowering.

## Risks
The risk is incorrect parsing or honoring of the `static` modifier, especially for `*`, `1`, `5`, and `20`. A scheduler bug would show up as wrong per-element arithmetic because each kernel encodes the chosen parameter in the output.

## Test/Build Signals
A passing run means every assertion about per-element offsets or gang-ID grouping holds. `gang-static-2.c` intentionally exits early on host fallback because the scheduling shape is only meaningful on real accelerators. The main signal is successful compilation followed by completion without triggering the file's `abort`, `assert`, or `__builtin_abort` checks.

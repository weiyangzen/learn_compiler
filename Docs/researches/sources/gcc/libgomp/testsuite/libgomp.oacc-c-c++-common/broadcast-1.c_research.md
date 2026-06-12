# Research: sources/gcc/libgomp/testsuite/libgomp.oacc-c-c++-common/broadcast-1.c

## Purpose
This test family checks worker/vector broadcast behavior: values decided at gang or worker scope must remain coherent when consumed by lower levels of the OpenACC hierarchy.

## Important APIs/Data Structures
Local functions: `test`, `main`. Key OpenACC directives here are `#pragma acc parallel num_gangs(16) num_workers(4) vector_length(32) copyout(A)`, `#pragma acc loop gang`, `#pragma acc loop worker vector`. Direct includes in this file are `#include <assert.h>`, `#include <math.h>`.

## Control Flow
`test` launches a fixed gang/worker/vector configuration and chooses between two worker-vector loops based on the scalar argument `x`. `main` runs the kernel twice and then walks the full matrix to confirm every element saw the right branch-local value.

## Dependencies
Compile-time dependencies are the listed headers `<assert.h>`, `<math.h>`.

## Integration Points
It primarily integrates with the explicit `parallel` execution path and its associated data-clause lowering.

## Risks
The backend could materialize the branch condition only in one lane, fail to broadcast it to the vector partition, or corrupt control flow when worker/vector state is live across the branch boundary.

## Test/Build Signals
A good run fills the matrix with `-1` for `test(0)` and `1` for `test(1)`. Because the file comment calls out nvptx specifically, backend compilation without miscompilation is part of the signal. The main signal is successful compilation followed by completion without triggering the file's `abort`, `assert`, or `__builtin_abort` checks.

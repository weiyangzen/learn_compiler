# Research: sources/gcc/libgomp/testsuite/libgomp.oacc-c-c++-common/kernels-loop-collapse.c

## Purpose
This file checks `collapse(2)` on a loop nest inside a `kernels` region and keeps the loop nest out of line via `noinline`/`noclone`.

## Important APIs/Data Structures
Local functions: `__attribute__`, `main`. Key OpenACC directives here are `#pragma acc kernels`, `#pragma acc loop collapse(2)`. Direct includes in this file are `#include <stdlib.h>`.

## Control Flow
`main` zeros the global matrix, calls `foo(N, N)`, and then verifies that every entry became `1`. `foo` encloses the collapsed doubly nested loop inside a `kernels` region.

## Dependencies
Compile-time dependencies are the listed headers `<stdlib.h>`.

## Integration Points
It primarily integrates with the `kernels` analysis/decomposition path rather than only the explicit `parallel loop` path.

## Risks
The risk is incorrect loop flattening or mishandling of function parameters `m` and `n` when the loop is outlined for offload.

## Test/Build Signals
Runtime success means every matrix entry was visited exactly once and set to `1`. The main signal is successful compilation followed by completion without triggering the file's `abort`, `assert`, or `__builtin_abort` checks.

# Research: sources/gcc/libgomp/testsuite/libgomp.oacc-c-c++-common/kernels-loop-and-seq-5.c

## Purpose
This subfamily checks ordering between sequential statements and automatically analyzed loops inside a `kernels` region.

## Important APIs/Data Structures
Local functions: `foo`, `main`. Key OpenACC directives here are `#pragma acc kernels copyout(r) copy (a[0:N])`. Direct includes in this file are `#include <stdlib.h>`.

## Control Flow
Each variant defines `foo`, performs one sequential scalar statement and one loop in a different order, and then returns or stores a value that reveals whether the scalar operation executed before or after the loop body. `main` feeds a small array into `foo` and checks the returned value.

## Dependencies
Compile-time dependencies are the listed headers `<stdlib.h>`.

## Integration Points
It primarily integrates with the `kernels` analysis/decomposition path rather than only the explicit `parallel loop` path.

## Risks
The risk is that the compiler treats the whole kernels body like one parallel loop and reorders or fuses the scalar statement incorrectly relative to the loop.

## Test/Build Signals
A passing run is whichever return value the source encodes for that ordering, typically `1`, `2`, or the original `a[0]`. The main signal is successful compilation followed by completion without triggering the file's `abort`, `assert`, or `__builtin_abort` checks.

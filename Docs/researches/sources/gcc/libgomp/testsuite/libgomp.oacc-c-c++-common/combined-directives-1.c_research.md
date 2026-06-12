# Research: sources/gcc/libgomp/testsuite/libgomp.oacc-c-c++-common/combined-directives-1.c

## Purpose
This file checks that combined directives such as `parallel loop` and `kernels loop` behave like the corresponding spelled-out compound constructs.

## Important APIs/Data Structures
Local functions: `main`. Key OpenACC directives here are `#pragma acc parallel loop copy (a[0:N]) copy (b[0:N])`, `#pragma acc kernels loop copy (a[0:N]) copy (b[0:N])`. Direct includes in this file are `#include <stdlib.h>`.

## Control Flow
`main` runs one `parallel loop` and one `kernels loop` over the same arrays, validating that data movement and arithmetic updates happen exactly once per element in both forms.

## Dependencies
Compile-time dependencies are the listed headers `<stdlib.h>`. Dejagnu metadata in the header uses `dg-do`, which is part of how the testsuite selects devices, expected failures, output matching, or extra compiler flags.

## Integration Points
The file deliberately compares or mixes `kernels` and `parallel` execution paths, so it integrates multiple OpenACC lowering pipelines in one test.

## Risks
The main risk is parser or lowering divergence between combined syntax and the decomposed internal representation, which would show up as wrong values or missing data copies.

## Test/Build Signals
A passing run requires the first phase to produce `a[i] == 3` and the second to produce `a[i] == 6` while `b` tracks the per-phase scalar updates. The main signal is successful compilation followed by completion without triggering the file's `abort`, `assert`, or `__builtin_abort` checks.

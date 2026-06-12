# Research: sources/gcc/libgomp/testsuite/libgomp.oacc-c-c++-common/combined-reduction.c

## Purpose
This is a focused regression test for combined `parallel loop reduction` handling with multiple reduction variables.

## Important APIs/Data Structures
Local functions: `main`. Key OpenACC directives here are `#pragma acc parallel loop reduction(+:v1, v2)`. Direct includes in this file are `#include <assert.h>`.

## Control Flow
Control flow is a single counted loop inside one combined directive, followed by assertions that both reduction variables reached the loop trip count.

## Dependencies
Compile-time dependencies are the listed headers `<assert.h>`. Dejagnu metadata in the header uses `dg-do`, which is part of how the testsuite selects devices, expected failures, output matching, or extra compiler flags.

## Integration Points
It primarily integrates with the explicit `parallel` execution path and its associated data-clause lowering.

## Risks
The risk is that only one listed reduction is materialized, or that combined-directive parsing drops the reduction clause while still accepting the syntax.

## Test/Build Signals
Success means both `v1` and `v2` equal `n` after the kernel. The main signal is successful compilation followed by completion without triggering the file's `abort`, `assert`, or `__builtin_abort` checks.

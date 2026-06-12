# Research: sources/gcc/libgomp/testsuite/libgomp.oacc-c-c++-common/declare-4.c

## Purpose
This file exercises OpenACC `declare` mappings for globals, locals, or routine-visible storage, depending on the specific variant.

## Important APIs/Data Structures
Local functions: `func`, `main`. Key OpenACC directives here are `#pragma acc declare create (b)`, `#pragma acc routine`, `#pragma acc parallel copy (a)`. Direct includes in this file are `#include <stdlib.h>`, `#include <openacc.h>`.

## Control Flow
The control flow typically seeds declared objects, checks whether they are present with `acc_is_present` or by direct use in kernels/routines, and then validates that declared storage remains usable across separate compute regions and helper functions.

## Dependencies
Compile-time dependencies are the listed headers `<stdlib.h>`, `<openacc.h>`.

## Integration Points
It primarily integrates with the explicit `parallel` execution path and its associated data-clause lowering. OpenACC declaration mapping is the integration boundary: data declared in one lexical scope must stay accessible across later kernels, routines, or helper calls.

## Risks
The main risks are front-end handling of `declare` placement, lifetime mismatches between declared objects and compute regions, and offload inclusion of routines that access declared data. `declare-2.c` and `declare-4.c` also validate routine calls that consume declared globals, while `declare-3.c` checks `deviceptr` and the `present_or_*` family on scalar locals.

## Test/Build Signals
A passing build means the declared objects are accepted in the expected scopes; runtime success is each value or presence assertion succeeding after the corresponding kernel or routine call. The main signal is successful compilation followed by completion without triggering the file's `abort`, `assert`, or `__builtin_abort` checks.

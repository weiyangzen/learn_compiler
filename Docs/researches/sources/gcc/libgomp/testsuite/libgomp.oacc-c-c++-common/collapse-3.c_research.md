# Research: sources/gcc/libgomp/testsuite/libgomp.oacc-c-c++-common/collapse-3.c

## Purpose
These run tests validate `collapse(...)` canonicalization for OpenACC loops, including computed collapse operands, reductions, reverse-step loops, and mixed declaration styles.

## Important APIs/Data Structures
Local functions: `main`. Key OpenACC directives here are `#pragma acc parallel`, `#pragma acc loop collapse(4 - 1)`, `#pragma acc loop collapse(2) reduction(|:l)`, `#pragma acc loop collapse(2) reduction(|:l2)`. Direct includes in this file are `#include <string.h>`, `#include <stdlib.h>`, `#include <stdio.h>`.

## Control Flow
Each file initializes small arrays or counters, launches one or more `parallel` regions with collapsed loops, then compares the observed iteration mapping against a host-side reference. The files differ mainly in loop bounds: `collapse-2.c` and `collapse-3.c` cover negative bounds and `>`/`>=` conditions, while `collapse-4.c` checks the value of a reduction over an untouched array.

## Dependencies
Compile-time dependencies are the listed headers `<string.h>`, `<stdlib.h>`, `<stdio.h>`. Dejagnu metadata in the header uses `dg-do`, which is part of how the testsuite selects devices, expected failures, output matching, or extra compiler flags.

## Integration Points
It primarily integrates with the explicit `parallel` execution path and its associated data-clause lowering.

## Risks
The exposed risks are incorrect linearization of the iteration space, wrong handling of descending loops, and invalid scoping of loop indices when declarations appear in nested `for` statements.

## Test/Build Signals
Runtime success is simply the absence of `abort()`. Each file turns a malformed collapse expansion into a small, deterministic mismatch in array contents or reduction totals. The main signal is successful compilation followed by completion without triggering the file's `abort`, `assert`, or `__builtin_abort` checks.

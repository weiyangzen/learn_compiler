# Research: sources/gcc/libgomp/testsuite/libgomp.oacc-c-c++-common/atomic_capture-3.c

## Purpose
This run test stress-checks `atomic capture` lowering across many expression forms, including pre/post increment, compound assignments, and integer, `long long`, and floating-point operands. It exists to catch code-generation or scheduling changes that break the indivisible read-modify-write contract.

## Important APIs/Data Structures
Local functions: `main`. Key OpenACC directives here are `#pragma acc data copy (igot, idata[0:N])`, `#pragma acc parallel loop`, `#pragma acc atomic capture`, `#pragma acc data copy (lgot, ldata[0:N])`, `#pragma acc data copy (fgot, fdata[0:N])`. Direct includes in this file are `#include <stdlib.h>`.

## Control Flow
The single `main` routine repeatedly initializes host arrays and scalars, launches a `parallel loop` inside short-lived `data` regions, and applies one `atomic capture` form per block. After each kernel it validates the final accumulator value and, in selected cases, checks captured array extrema to ensure the pre-update value rather than the post-update value was stored.

## Dependencies
Compile-time dependencies are the listed headers `<stdlib.h>`. Dejagnu metadata in the header uses `dg-do`, `dg-additional-options`, which is part of how the testsuite selects devices, expected failures, output matching, or extra compiler flags.

## Integration Points
It primarily integrates with the explicit `parallel` execution path and its associated data-clause lowering.

## Risks
The main risk surface is misordered capture semantics: a backend may emit the update before the captured store, lose atomicity under vectorization, or mishandle non-commutative forms such as subtraction and division. `atomic_capture-3.c` adds modulo scheduling flags, so it is also guarding against scheduler rewrites that preserve scalar code but break offloaded atomic sequencing.

## Test/Build Signals
Successful execution means every `abort()` guard stays dormant over the full operator matrix. For `atomic_capture-3.c`, the added `-fmodulo-sched -fmodulo-sched-allow-regmoves` options are themselves a build signal: the test is intended to pass even when that optimizer pipeline is enabled. Compiler options and effective-target filters in the header are part of the build signal; this file is only meaningful when the requested offload/runtime features are present.

# Research: sources/gcc/libgomp/config/darwin/thread-stacksize.h

## Purpose
This header raises libgomp's default worker stack size on Darwin to compensate for the platform's relatively small default thread stack.

## Important APIs/Data Structures
It exports `#define GOMP_DEFAULT_STACKSIZE (2 * 1024 * 1024)`.

## Control Flow
There is no executable logic. Generic thread-startup code reads the macro when no user-specified `OMP_STACKSIZE` or `GOMP_STACKSIZE` is present.

## Dependencies
It depends on the generic runtime's stack-size selection path and on Darwin's pthread defaults being smaller than libgomp considers safe.

## Integration Points
This file is part of the host portability layer, overriding the global default only for Darwin builds.

## Risks
If runtime stack usage grows beyond 2 MiB or Darwin defaults change, this compile-time constant may become too small or unnecessarily large.

## Test/Build Signals
Signals include successful worker creation on Darwin without user stack overrides and absence of stack-exhaustion issues in representative parallel workloads.

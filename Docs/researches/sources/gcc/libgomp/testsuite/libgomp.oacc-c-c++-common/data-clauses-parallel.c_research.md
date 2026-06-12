# Research: sources/gcc/libgomp/testsuite/libgomp.oacc-c-c++-common/data-clauses-parallel.c

## Purpose
This wrapper instantiates the shared data-clause test body from `data-clauses.h` with `CONSTRUCT` set to `parallel`.

## Important APIs/Data Structures
Direct includes in this file are `#include "data-clauses.h"`.

## Control Flow
There is no local runtime logic beyond macro definition and inclusion. The included header provides the executable `main` and all validations.

## Dependencies
Compile-time dependencies are the listed headers `"data-clauses.h"`. The wrappers depend directly on the listed shared header `data-clauses.h` for the executable body.

## Integration Points
Its integration point is the standard libgomp OpenACC compile-and-run pipeline: front end parsing, offload lowering, runtime launch, and result copy-back.

## Risks
The integration point is direct textual inclusion of the listed header. If this wrapper fails, the likely causes are preprocessing issues, construct-specific lowering differences, or semantics drift in the chosen OpenACC construct.

## Test/Build Signals
Build success means the header compiles in this wrapper context; runtime success is inherited from the many `__builtin_abort()` checks in `data-clauses.h`. The main signal is successful compilation followed by completion without triggering the file's `abort`, `assert`, or `__builtin_abort` checks.

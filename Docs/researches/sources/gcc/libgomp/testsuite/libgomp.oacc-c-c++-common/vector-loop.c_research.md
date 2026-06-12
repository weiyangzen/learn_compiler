# Research: sources/gcc/libgomp/testsuite/libgomp.oacc-c-c++-common/vector-loop.c

## Purpose
Basic correctness test for an OpenACC vector loop with an explicit `vector_length(32)`.

## Important APIs/Data Structures
Uses global arrays `a`, `b`, `c`, scalar `n`, and a single `#pragma acc parallel vector_length(32)` region containing `#pragma acc loop vector`.

## Control Flow
`main` initializes `a` and `b`, launches the vector kernel computing `c[i] = a[i] + b[i]`, and then validates every output element on the host with `abort()` on mismatch.

## Dependencies
Depends on standard OpenACC parallel/vector loop lowering and `<stdlib.h>`. There are no special target filters or debug-output expectations.

## Integration Points
Serves as a compact sanity check for vector-loop code generation and data movement. It is a simpler control than the specialized vector-length geometry tests.

## Risks
The kernel is simple enough that many backend bugs would only show up on more complex loop nests. It also does not inspect launch geometry, only final values.

## Test/Build Signals
Marked `dg-do run`; pass/fail is purely the host-side verification of the computed sums.

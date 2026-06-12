# Research: sources/gcc/libgfortran/intrinsics/eoshift0.c

## Purpose
This file implements the `EOSHIFT` intrinsic variant where the boundary fill is scalar or implicit, not array-valued.

## Important APIs/Data Structures
The core worker is `eoshift0`, and `DEFINE_EOSHIFT(N)` exports integer-kind-specific wrappers plus character and `CHARACTER(KIND=4)` variants. The routine uses descriptor stride/extent arrays and optional scalar boundary bytes `pbound`, plus filler bytes for the default padding value.

## Control Flow
The function allocates or validates the result descriptor, then decides whether it can collapse higher dimensions into larger contiguous blocks when shifting along a nonleading dimension. It computes the live portion length after positive or negative shifting, copies the remaining source elements with either one block `memcpy` or an elementwise loop, and fills the vacated slots from the scalar boundary or a default filler. It then advances through the remaining sections using descriptor counters.

## Dependencies
It depends on `libgfortran.h`, `<string.h>`, descriptor helpers, `size0`, and compile-time bounds-check support.

## Integration Points
This is the generic scalar-boundary implementation behind `EOSHIFT` lowering. Character wrappers choose blank fillers, while noncharacter wrappers use zero bytes unless an explicit scalar boundary is supplied.

## Risks
The optimization that reinterprets some higher-dimensional shifts as block moves is subtle and depends on exact contiguity in both source and destination descriptors. Incorrect handling of negative shifts, zero lengths, or filler-length replication for character kinds would produce hard-to-debug data corruption.

## Test/Build Signals
Tests should cover positive and negative shifts, explicit scalar boundaries, default fill behavior, contiguous versus noncontiguous arrays, nonleading shift dimensions, and character-kind padding rules.

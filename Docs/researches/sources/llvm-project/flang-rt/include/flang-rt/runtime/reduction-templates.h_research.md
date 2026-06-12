# Research: sources/llvm-project/flang-rt/include/flang-rt/runtime/reduction-templates.h

## Purpose

`reduction-templates.h` contains the shared traversal machinery for reduction intrinsics such as SUM, PRODUCT, MAXVAL/MINVAL, FINDLOC, MAXLOC/MINLOC, and NORM2.

## Important APIs/Data Structures

Important APIs include `DoTotalReduction`, `GetTotalReduction`, `GetExpandedSubscripts`, `ReduceDimToScalar`, `ReduceDimMaskToScalar`, `PartialReduction`, typed helper templates, `DoMaxMinNorm2`, `Norm2AccumType`, `Norm2Accumulator`, and `Norm2Helper`.

## Control Flow

Total reductions iterate all array elements, optionally checking a conforming mask. Partial reductions allocate/shape a result descriptor, expand result subscripts back into source subscripts with one reduced dimension, reinitialize an accumulator per result element, and collect final values. NORM2 uses scaled accumulation to avoid overflow and underflow.

## Dependencies

The header depends on descriptors, `numeric-templates.h`, `terminator.h`, `tools.h`, `CppTypeFor`, masks, type-code dispatch, and accumulator classes supplied by individual intrinsic implementations.

## Integration Points

Reduction implementation files instantiate this framework for numeric, character, logical, and location reductions. Quadmath `norm2.cpp` reuses the NORM2 accumulator for REAL(16).

## Risks

DIM validation, mask conformability, result descriptor allocation, and accumulator identity values are correctness-critical. Total reductions for location intrinsics return vectors, while partial reductions return allocated descriptors, so callers must match ABI expectations.

## Test/Build Signals

Build signals are broad template instantiation across reduction sources. Test signals include masked and unmasked reductions, scalar masks, zero-sized arrays, bad DIM crashes, partial result shape, location result kind, and NORM2 scaling on extreme magnitudes.

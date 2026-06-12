# Research: sources/llvm-project/flang-rt/lib/quadmath/norm2.cpp

## Purpose

`norm2.cpp` exports total and DIM-specific REAL(16) `NORM2` runtime entries.

## Important APIs/Data Structures

`Norm2_16(const Descriptor &, const char *, int, int)` returns a scalar REAL(16) total reduction. `Norm2DimReal16(Descriptor &, const Descriptor &, int, const char *, int)` fills a result descriptor for a partial reduction.

## Control Flow

The total entry calls `GetTotalReduction` with `Norm2Accumulator<16>`. The DIM entry validates the source type as REAL(16), constructs a `Terminator`, and delegates to `Norm2Helper<16>` for total-or-partial descriptor handling.

## Dependencies

It depends on quadmath math traits, `reduction-templates.h`, descriptors, `Terminator`, and type-code validation.

## Integration Points

Lowered REAL(16) NORM2 operations use these entries so the generic scaled-accumulation reduction can operate with backend REAL(16) sqrt/abs traits.

## Risks

Descriptor type validation is explicit in the DIM path but relies on `GetTotalReduction` checks in the total path. Partial result allocation and mask-free behavior must match generic NORM2 semantics.

## Test/Build Signals

Build signals are conditional symbol emission and template instantiation. Tests should cover rank-one total reductions, DIM reductions, zero-sized arrays, extreme magnitudes, NaN/infinity behavior, and descriptor result shape.

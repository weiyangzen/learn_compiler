# Research: sources/llvm-project/flang-rt/lib/quadmath/spacing.cpp

## Purpose

`spacing.cpp` exports the REAL(16) `SPACING` intrinsic runtime entry.

## Important APIs/Data Structures

`Spacing16(F128Type x)` returns `Spacing<113>(x)`.

## Control Flow

The shared template obtains REAL(16) TINY, handles NaN/infinity/zero, computes an exponent-based spacing, and clamps results below TINY to TINY.

## Dependencies

It depends on `math-entries.h`, `numeric-template-specs.h`, and `Spacing` from `numeric-templates.h`.

## Integration Points

Lowered REAL(16) `SPACING` calls use this runtime symbol in the quadmath support path.

## Risks

The precision constant and TINY specialization must match binary128. Compiler precedent is intentionally followed for clamping, so behavior can differ from a literal standard formula near TINY.

## Test/Build Signals

Build signals are conditional symbol emission. Tests should cover zero, tiny/subnormal ranges, ordinary values, infinities, and NaNs.

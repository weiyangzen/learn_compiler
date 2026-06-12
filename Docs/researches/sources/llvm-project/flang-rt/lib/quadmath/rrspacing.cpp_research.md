# Research: sources/llvm-project/flang-rt/lib/quadmath/rrspacing.cpp

## Purpose

`rrspacing.cpp` exports the REAL(16) `RRSPACING` intrinsic runtime entry.

## Important APIs/Data Structures

`RRSpacing16(F128Type x)` returns `RRSpacing<113>(x)`.

## Control Flow

The shared numeric template handles NaN, infinity, and zero, then scales the absolute value by the REAL(16) precision-derived exponent.

## Dependencies

It depends on `math-entries.h`, `numeric-template-specs.h`, and `RRSpacing` from `numeric-templates.h`.

## Integration Points

Lowered REAL(16) `RRSPACING` calls link to this wrapper in the quadmath runtime.

## Risks

The precision constant must remain 113 for IEEE binary128. Backend classification and exponent operations control edge behavior.

## Test/Build Signals

Build signals are conditional symbol emission. Tests should cover normal/subnormal values, zero, infinities, NaNs, and precision-scaled results.

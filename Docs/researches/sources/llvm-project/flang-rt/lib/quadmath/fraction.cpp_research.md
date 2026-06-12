# Research: sources/llvm-project/flang-rt/lib/quadmath/fraction.cpp

## Purpose

`fraction.cpp` exports the REAL(16) `FRACTION` intrinsic runtime entry.

## Important APIs/Data Structures

`Fraction16(F128Type)` is the exported API and returns the generic `Fraction(x)` result.

## Control Flow

After including REAL(16) math traits, the entry delegates to `Fraction`, which preserves NaNs and zeros, maps infinities to quiet NaN, and otherwise uses the REAL(16) `frexp` specialization.

## Dependencies

It depends on `math-entries.h`, `numeric-template-specs.h`, and the selected backend's `frexp`/classification functions.

## Integration Points

Lowered REAL(16) `FRACTION` calls link to this entry in the quadmath support path.

## Risks

Signed zero and NaN payload behavior depend on template/backend details. Unsupported backend specialization would crash through math-entry fallback.

## Test/Build Signals

Build signals are conditional symbol emission. Tests should cover normal values, subnormals, signed zero, infinities, and NaNs.

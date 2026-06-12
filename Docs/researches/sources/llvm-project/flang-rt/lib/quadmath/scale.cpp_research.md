# Research: sources/llvm-project/flang-rt/lib/quadmath/scale.cpp

## Purpose

`scale.cpp` exports the REAL(16) `SCALE` intrinsic runtime entry.

## Important APIs/Data Structures

`Scale16(F128Type x, std::int64_t p)` returns `LDEXPTy<F128Type>::compute(x, saturated_int_p)`.

## Control Flow

The entry converts the 64-bit exponent to `int`; if it does not round-trip, it saturates to `int` min or max before calling the REAL(16) `ldexp` trait.

## Dependencies

It depends on `math-entries.h`, `numeric-template-specs.h`, `<limits>`, and backend `Ldexp` support.

## Integration Points

Lowered REAL(16) `SCALE` calls use this symbol to avoid relying on unavailable standard `ldexp` overloads.

## Risks

Very large exponent arguments saturate to `int`, so overflow/underflow behavior is then backend-defined. Correct REAL(16) `ldexp` specialization is required.

## Test/Build Signals

Build signals are conditional symbol emission. Tests should cover positive/negative exponents, huge exponent saturation, zero, infinities, NaNs, and normal scaling.

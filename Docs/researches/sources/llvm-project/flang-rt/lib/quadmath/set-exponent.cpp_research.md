# Research: sources/llvm-project/flang-rt/lib/quadmath/set-exponent.cpp

## Purpose

`set-exponent.cpp` exports the REAL(16) `SET_EXPONENT` intrinsic runtime entry.

## Important APIs/Data Structures

`SetExponent16(F128Type x, std::int64_t p)` delegates to the shared `SetExponent` template.

## Control Flow

The generic template preserves NaNs and zeros, maps infinities to quiet NaN, computes the current exponent with REAL(16) `ilogb`, saturates exponent adjustment to `int`, and scales with REAL(16) `ldexp`.

## Dependencies

It depends on `math-entries.h`, `numeric-template-specs.h`, and `SetExponent` from `numeric-templates.h`.

## Integration Points

Lowered REAL(16) `SET_EXPONENT` calls link to this quadmath wrapper.

## Risks

Edge behavior depends on backend classification and `ldexp`. Signed zero preservation is handled by the template and should not be broken by backend changes.

## Test/Build Signals

Build signals are conditional symbol emission. Tests should cover normal values, huge exponent arguments, signed zero, infinities, and NaNs.

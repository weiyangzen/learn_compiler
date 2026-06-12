# Research: sources/llvm-project/flang-rt/lib/quadmath/exponent.cpp

## Purpose

`exponent.cpp` exports REAL(16) `EXPONENT` runtime entries returning INTEGER(4) or INTEGER(8) results.

## Important APIs/Data Structures

`Exponent16_4(F128Type)` and `Exponent16_8(F128Type)` are exported when 128-bit floating support is enabled.

## Control Flow

The file includes `math-entries.h` and `numeric-template-specs.h`, then forwards the REAL(16) argument to the generic `Exponent<integer-result>()` template specialized through REAL(16) math traits.

## Dependencies

It depends on quadmath math entries, REAL(16) numeric trait specializations, and `numeric-templates.h` semantics for NaN, infinity, zero, and ilogb handling.

## Integration Points

Compiler-lowered calls for `EXPONENT` on REAL(16) values use these symbols instead of instantiating unsupported host math inline.

## Risks

Result kind must match the lowered caller. Backend `ilogb`/classification behavior drives edge cases; infinities and NaNs map to HUGE of the integer result type through the template.

## Test/Build Signals

Build signals are exported symbols under `HAS_LDBL128 || HAS_FLOAT128`. Tests should cover zero, normal/subnormal values, infinities, NaNs, and both integer result kinds.

# Research: sources/llvm-project/libcxx/include/__random/clamp_to_integral.h

## Purpose
Provides internal helpers to safely convert floating-point values to integral types by clamping to the destination range before conversion.

## Important APIs/Data Structures
Defines `__max_representable_int_for_float<_IntT, _FloatT>()` and `__clamp_to_integral<_IntT>(_RealT)`. The former computes the largest integer exactly representable by a float type; the latter clamps against that threshold and the integral lower bound.

## Control Flow
Compile-time assertions validate floating/integral type categories and supported radix. Conversion checks whether the real value is greater than the next representable float above the max integral threshold, less than or equal to the lowest integral value, or safely castable.

## Dependencies
Depends on `<cmath>`, `<limits>`, `__config`, and type traits assumed available in libc++ internals.

## Integration Points
Used by random distributions that convert generated real values to integer result domains while avoiding undefined overflow conversions.

## Risks
The behavior is undefined for NaN input by design. The helper assumes binary floating-point and only supports standard float, double, and long double.

## Test/Build Signals
Tests should cover float/double/long double thresholds, signed and unsigned integral destinations, max/min clamping, and NaN exclusion.

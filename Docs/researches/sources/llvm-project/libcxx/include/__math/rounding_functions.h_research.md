# Research: sources/llvm-project/libcxx/include/__math/rounding_functions.h

## Purpose
Collects internal overloads for rounding, nearest-integer, and adjacent-representable floating functions.

## Important APIs/Data Structures
Provides overloads for `ceil`, `floor`, `llrint`, `llround`, `lrint`, `lround`, `nearbyint`, `nextafter`, `nexttoward`, `rint`, `round`, and `trunc`. Templates cover integral inputs and mixed arithmetic promotion where appropriate.

## Control Flow
Most overloads are direct builtin calls. Integral single-argument overloads return `double` or integer result types according to the standard function. `nextafter` promotes two arithmetic operands; `nexttoward` accepts a `long double` destination and converts integral sources through the double overload.

## Dependencies
Uses `__config`, arithmetic and integral type traits, `is_same`, and promotion traits.

## Integration Points
Forms the libc++ `<cmath>` rounding layer and exposes consistent overloads regardless of C library declarations.

## Risks
Rounding functions are sensitive to floating environment rounding modes and exception flags. `round(float)` currently calls `__builtin_round` rather than the suffixed spelling, so return conversion and builtin selection deserve coverage. `nextafter`/`nexttoward` signed zero and boundary behavior are delicate.

## Test/Build Signals
Tests should cover all return types, rounding-mode-sensitive functions, half-way values, overflow to integer result types, adjacent value stepping, signed zero, infinities, and NaNs.

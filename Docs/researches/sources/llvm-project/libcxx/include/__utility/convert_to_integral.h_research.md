# Research: sources/llvm-project/libcxx/include/__utility/convert_to_integral.h

## Purpose
Normalizes integral, floating, enum, and optional 128-bit values to integral-like types for internal algorithms.

## Important APIs/Data Structures
Overloads of `__convert_to_integral` return the same standard integer type, convert floating point to `long long`, preserve 128-bit integers when available, and convert enums through promoted underlying type.

## Control Flow
Overload resolution chooses exact integer overloads first, SFINAE floating-point overload next, and enum-only template when `__sfinae_underlying_type` provides a promoted underlying type.

## Dependencies
Uses `is_floating_point`, `is_enum`, `underlying_type`, and `enable_if`.

## Integration Points
Used by algorithms or numeric utilities that need integral dispatch from enum and arithmetic inputs.

## Risks
Floating conversion to `long long` can truncate and is intended for internal contexts that know this is acceptable. Non-enum class types should SFINAE away.

## Test/Build Signals
Compile/runtime tests should cover every overload family, enum promotion, 128-bit gates, and rejection of unsupported types.

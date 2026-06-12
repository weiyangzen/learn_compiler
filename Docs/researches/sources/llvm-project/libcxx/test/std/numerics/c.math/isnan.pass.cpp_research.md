# Research: sources/llvm-project/libcxx/test/std/numerics/c.math/isnan.pass.cpp

## Purpose
This test validates `std::isnan` across floating-point, integral, and convertible-to-floating inputs, including C++23 constexpr checks when available.

## Important APIs/Data Structures
The central API is `std::isnan`. `TestFloat` checks that only quiet and signaling NaNs classify as NaN. `TestInt` verifies integers are never NaN. `ConvertibleTo<T>` confirms user-defined conversions to floating types are accepted.

## Control Flow
`main()` runs floating-point and integral type lists through their respective functors. Each functor performs runtime checks and, in C++23+, static assertions. The final block calls `std::isnan` on wrappers convertible to float, double, and long double.

## Dependencies
The file includes `<cassert>`, `<cmath>`, `<limits>`, `test_macros.h`, and `type_algorithms.h`. It is unsupported on Windows because libc++ does not own that classification implementation.

## Integration Points
This is part of libc++'s `<cmath>` classification suite and follows the same type-list pattern as related classification tests.

## Risks
Signaling NaN availability and behavior are platform-sensitive. The test assumes `numeric_limits<T>` exposes meaningful NaN values for floating-point types in the shared type list.

## Test/Build Signals
Passing confirms correct NaN classification for finite values, infinities, zeros, quiet NaNs, signaling NaNs, integers, convertibles, and constexpr mode.

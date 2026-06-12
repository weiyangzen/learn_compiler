# Research: sources/llvm-project/libcxx/test/std/numerics/c.math/signbit.pass.cpp

## Purpose
This test validates `std::signbit` for floating-point, integral, and convertible-to-floating inputs, including C++23 constexpr checks where supported.

## Important APIs/Data Structures
The tested API is `std::signbit`. `TestFloat` checks positive and negative zero, finite extremes, infinities, and NaNs. `TestInt` checks signed and unsigned integer semantics. `ConvertibleTo<T>` confirms overloads accept user-defined conversions to floating types.

## Control Flow
`main()` applies floating and integral type lists through their functors. Each functor performs runtime checks and C++23 static assertions. The final block verifies convertible float, double, and long double wrappers do not report a sign bit when converting to zero.

## Dependencies
The file includes `<cassert>`, `<cmath>`, `<limits>`, `<type_traits>`, `test_macros.h`, and `type_algorithms.h`. It is unsupported on Windows and Apple Clang 17. GCC receives `-Wno-bool-compare`.

## Integration Points
This file is part of libc++'s `<cmath>` classification/sign tests. It validates both public overload behavior and compiler builtin constexpr support for signbit.

## Risks
Compiler support for constexpr `__builtin_signbit` varies, motivating the Apple Clang exclusion. Warnings for bool comparisons require special GCC flags. Negative zero behavior must be preserved by the platform.

## Test/Build Signals
Passing confirms sign-bit classification for positive/negative zero, infinities, signed integers, unsigned integers, convertibles, and C++23 constexpr mode.

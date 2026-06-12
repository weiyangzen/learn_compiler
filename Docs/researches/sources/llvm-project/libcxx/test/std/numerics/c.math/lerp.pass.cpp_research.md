# Research: sources/llvm-project/libcxx/test/std/numerics/c.math/lerp.pass.cpp

## Purpose
This C++20 test validates `std::lerp` overloads for float, double, and long double. It checks constexpr behavior, return type, noexcept status, exact simple interpolation results, and infinity/NaN edge behavior.

## Important APIs/Data Structures
The tested API is `std::lerp(a, b, t)`. `constexpr_test<T>()` verifies simple constant-evaluation cases. `test<T>()` checks type, `LIBCPP_ASSERT_NOEXCEPT`, exact interpolation at `t` values 0, 0.5, 1, and 2, plus max and infinity cases.

## Control Flow
`main()` statically asserts `constexpr_test` for float, double, and long double, then runs `test<T>()` for the same types. Each `test` invocation performs direct `assert` checks and uses `std::isnan` for the `lerp(0, 0, inf)` case.

## Dependencies
The file includes `<cmath>`, `<limits>`, `<type_traits>`, `<cassert>`, `test_macros.h`, and `fp_compare.h`. It is unsupported before C++20.

## Integration Points
This is part of libc++'s `<cmath>` C++20 coverage and checks the public interpolation function added to the standard library.

## Risks
The test uses exact comparisons only for simple values expected to be exactly representable. More subtle monotonicity and overflow-avoidance properties of `lerp` are outside this file's scope.

## Test/Build Signals
Passing confirms overload availability, constexpr/noexcept behavior, exact basic arithmetic results, and the expected NaN behavior for indeterminate infinite interpolation.

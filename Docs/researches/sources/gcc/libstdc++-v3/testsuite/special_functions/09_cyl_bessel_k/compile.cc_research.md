# Research: sources/gcc/libstdc++-v3/testsuite/special_functions/09_cyl_bessel_k/compile.cc

## Purpose
This compile-only test ensures the `<cmath>` declarations for `std::cyl_bessel_k` are present and overload resolution works for `float`, `double`, and `long double`.

## Important APIs and Data Structures
- `std::cyl_bessel_k`, `std::cyl_bessel_kf`, and `std::cyl_bessel_kl`.
- Only scalar locals are used to provide representative arguments.

## Control Flow
`test01()` sets one order and one argument per floating-point type and calls each overload. There is no output or assertion; successful compilation is the result.

## Dependencies
- `<cmath>`.
- C++11 compile-mode DejaGNU harness.
- `__STDCPP_WANT_MATH_SPEC_FUNCS__`.

## Integration Points
This gives a fast API-availability check that pairs with the heavier runtime tests. It catches missing declarations independently from any runtime math-library behavior.

## Risks
- No runtime validation or namespace alias checking.
- Only one representative call shape is covered.

## Test/Build Signals
- `dg-do compile` marks this as a header-surface probe.
- Any failure here points to declaration or overload exposure rather than implementation accuracy.


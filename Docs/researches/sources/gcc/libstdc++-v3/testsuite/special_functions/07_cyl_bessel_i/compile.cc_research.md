# Research: sources/gcc/libstdc++-v3/testsuite/special_functions/07_cyl_bessel_i/compile.cc

## Purpose
This compile-only test checks the `<cmath>` overload set for modified cylindrical Bessel `I`.

## Important APIs/Data Structures
- `std::cyl_bessel_i`
- `std::cyl_bessel_if`
- `std::cyl_bessel_il`
- Sample order and argument pairs for `float`, `double`, and `long double`

## Control Flow
- `test01()` uses `nu = 1/3` and `x = 0.5` in each precision and calls the overloads.
- The file succeeds if it compiles.

## Dependencies
- `<cmath>`
- `__STDCPP_WANT_MATH_SPEC_FUNCS__`

## Integration Points
- It validates the C++ public API surface independently of runtime correctness tests.

## Risks
- No runtime or result validation.

## Test/Build Signals
- `dg-do compile`
- C++11 compile success is the pass condition.

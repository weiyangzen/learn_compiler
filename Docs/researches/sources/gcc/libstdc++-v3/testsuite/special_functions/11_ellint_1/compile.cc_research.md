# Research: sources/gcc/libstdc++-v3/testsuite/special_functions/11_ellint_1/compile.cc

## Purpose
This compile-only test verifies that the `<cmath>` overloads for `std::ellint_1` are available when special math functions are enabled.

## Important APIs and Data Structures
- `std::ellint_1`, `std::ellint_1f`, and `std::ellint_1l`.
- `std::atan2` is used to generate a representative `phi` argument.
- No custom data structures appear.

## Control Flow
`test01()` creates typed `k` and `phi` values, calls every overload once, and returns. The test passes on successful compilation.

## Dependencies
- `<cmath>`.
- C++11 compile harness.
- `__STDCPP_WANT_MATH_SPEC_FUNCS__`.

## Integration Points
This is the namespace-std declaration check that backs up the runtime `ellint_1` tests.

## Risks
- Only one call shape is compiled.
- Return values are discarded, so semantic or ABI changes can slip through if declarations still parse.

## Test/Build Signals
- `dg-do compile` keeps this strictly at the API-surface level.
- Using `std::atan2` confirms that normal `<cmath>` support composes with the special-function declarations in the same header.


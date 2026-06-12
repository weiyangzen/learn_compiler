# Research: sources/gcc/libstdc++-v3/testsuite/26_numerics/headers/cmath/nextafter_c++23.cc

## Purpose
- This file is a libstdc++ testsuite case for `<cmath>` header coverage. It verifies `nextafter`/related declarations for the new C++23 floating-point typedefs.

## Important APIs/Data Structures
- Primary headers under test: <stdfloat>, <cmath>, <limits>.
- Key standard-library symbols exercised: std::numeric_limits, std::nextafter, std::signbit, std::fpclassify, std::float16_t, std::float32_t, std::float64_t, std::float128_t, std::bfloat16_t.
- Testsuite helper dependencies: <testsuite_hooks.h>.

## Control Flow
- The runtime path is linear: `main` dispatches test, and those helpers perform the assertions. The observable signal comes from 36 `VERIFY` checks, 2 `static_assert`s, and 0 `EXPECT_*` checks.

## Dependencies
- Direct includes: <stdfloat>, <cmath>, <limits>, <testsuite_hooks.h>.
- DejaGNU directives: // { dg-do run { target c++23 } }, // { dg-require-cmath "" }.
- Compile-time macro gates visible in the file: __STDCPP_FLOAT16_T__, __STDCPP_FLOAT32_T__, __STDCPP_FLOAT64_T__, __STDCPP_FLOAT128_T__, __STDCPP_BFLOAT16_T__.

## Integration Points
- Uses `testsuite_hooks.h` and the `VERIFY` macro, so pass/fail integrates with the normal libstdc++ runtime harness.

## Risks
- Extended floating-point coverage is heavily target-gated; skipped paths can hide regressions on less common math configurations.

## Test/Build Signals
- Primary DejaGNU mode: `run`.
- Directive summary: // { dg-do run { target c++23 } }, // { dg-require-cmath "" }.
- Assertion surface: `36` VERIFY calls, `2` static assertions, `0` EXPECT-style checks, `0` expected diagnostic markers.
- Named functions present: test, main.

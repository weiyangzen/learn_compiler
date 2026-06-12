# Research: sources/gcc/libstdc++-v3/testsuite/26_numerics/headers/cmath/equivalent_functions.cc

## Purpose
- This file is a libstdc++ testsuite case for `<cmath>` header coverage. It compares equivalent function spellings and namespace exposure for mathematically identical entry points.

## Important APIs/Data Structures
- Primary headers under test: <type_traits>, <cmath>, <math.h>.
- Key standard-library symbols exercised: std::is_same, std::acosf, std::asinf, std::atanf, std::atan2f, std::ceilf, std::cosf, std::coshf, std::expf, std::fabsf.
- Testsuite helper dependencies: <testsuite_hooks.h>.

## Control Flow
- The file is compile-time driven: translation-unit scope checks and 44 `static_assert` expressions validate the contract without a runtime harness.

## Dependencies
- Direct includes: <testsuite_hooks.h>, <type_traits>, <cmath>, <math.h>.
- DejaGNU directives: // { dg-do run { target c++11 } }.

## Integration Points
- Uses `testsuite_hooks.h` and the `VERIFY` macro, so pass/fail integrates with the normal libstdc++ runtime harness.

## Risks
- The test is small and targeted, so its main risk is narrow scope: it locks down one contract slice but not adjacent behaviors.

## Test/Build Signals
- Primary DejaGNU mode: `run`.
- Directive summary: // { dg-do run { target c++11 } }.
- Assertion surface: `96` VERIFY calls, `44` static assertions, `0` EXPECT-style checks, `0` expected diagnostic markers.
- Named functions present: test_float_global, test_float_overload, test_long_double_global, test_long_double_overload, main.

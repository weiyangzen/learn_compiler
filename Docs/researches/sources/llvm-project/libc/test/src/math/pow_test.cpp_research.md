# Research: sources/llvm-project/libc/test/src/math/pow_test.cpp

## Purpose
This file defines LLVM libc math unit tests for `pow`. It exercises the function directly through `LIBC_NAMESPACE::pow` and compares special cases, edge cases, sampled ranges, and MPFR reference results where the file requests MPFR matching.

## Important APIs/Data Structures
- `LIBC_NAMESPACE::pow` from `src/math/pow.h` is the function under test.
- `FPMatcher` supplies floating-point equality, exception, NaN, and MPFR comparison assertions.
- `mpfr::Operation` and MPFR match helpers provide high-precision reference comparisons.
- Concrete test cases declared here: `TrickyInputs`, `InFloatRange`.

## Control Flow
- The test runner executes each `TEST_F` case independently using the fixture alias declared in this file.
- Range and tricky-input tests iterate over explicit bit-pattern arrays or sampled integer bit ranges, convert values with `FPBits`, then compare the libc result against MPFR or expected floating-point state.

## Dependencies
- Direct includes from this file: `src/math/pow.h`, `test/UnitTest/FPMatcher.h`, `test/UnitTest/Test.h`, `utils/MPFRWrapper/MPFRUtils.h`.
- MPFR is required for reference-value checking in the tests that use `EXPECT_MPFR_MATCH_ALL_ROUNDING` or `ASSERT_MPFR_MATCH_ALL_ROUNDING`.

## Integration Points
- Integrates with `test/UnitTest/Test.h` through `TEST_F` cases and with `FPMatcher`/MPFR helpers for numeric assertions.
- The included `src/math/...` header links this test to the corresponding libc entrypoint object in the math test build.

## Risks
- Primary risk is mismatch between the local instantiation and the shared test helper assumptions for type width, rounding, and special values.

## Test/Build Signals
- Uses MPFR match assertions, so the CMake target must be built with MPFR-enabled libc math test support.
- A passing signal is all declared `TEST_F` cases completing without FP matcher, errno, or exception failures.
- No build was run for this research item; observations are from static inspection of the listed source file only.

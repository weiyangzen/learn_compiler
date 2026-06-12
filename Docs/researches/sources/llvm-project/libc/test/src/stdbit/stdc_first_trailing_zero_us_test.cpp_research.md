# Research: sources/llvm-project/libc/test/src/stdbit/stdc_first_trailing_zero_us_test.cpp

## Purpose
`sources/llvm-project/libc/test/src/stdbit/stdc_first_trailing_zero_us_test.cpp` is an LLVM libc unit test for `stdc_first_trailing_zero_us`, the C23 `<stdbit.h>` one-based index of the first trailing zero bit helper for `unsigned short` inputs. It verifies boundary and bit-pattern behavior against `USHRT_WIDTH` and the maximum-value macros from `src/__support/CPP/limits.h`.

## Important APIs/Data Structures
The tested API is `LIBC_NAMESPACE::stdc_first_trailing_zero_us`. The file uses LLVM libc's `TEST` and `EXPECT_EQ` assertions, integer-width constants such as `USHRT_WIDTH`, and casts to `unsigned short` where the narrow return or argument type matters. Local test cases: `ALL`, `ZeroHot`.

## Control Flow
Each test case builds simple bit patterns with shifts, complements, or max constants, calls `stdc_first_trailing_zero_us`, and compares the result to the expected value. Loop-based cases sweep every relevant bit position so the implementation is checked across the full width of `unsigned short` rather than only a few literals.

## Dependencies
Direct includes are `src/__support/CPP/limits.h`, `src/stdbit/stdc_first_trailing_zero_us.h`, `test/UnitTest/Test.h`. The implementation dependency is the matching `src/stdbit/stdc_first_trailing_zero_us.h` header; the test framework dependency is `test/UnitTest/Test.h`.

## Integration Points
The test is registered from `sources/llvm-project/libc/test/src/stdbit/CMakeLists.txt` in the `libc-stdbit-tests` suite and maps one-to-one to the libc stdbit entry point `stdc_first_trailing_zero_us`.

## Risks
The main risks are off-by-one indexing for first-bit functions, incorrect zero/max handling, promotion mistakes for narrow unsigned types, and undefined behavior if shift bounds are wrong. These tests intentionally focus on width boundaries that expose those errors.

## Test/Build Signals
A good signal is successful compilation of this file with the matching stdbit header and all local `EXPECT_EQ` checks passing. Failures usually point to an implementation mismatch for `unsigned short` width handling or a CMake dependency omission in the stdbit test target.

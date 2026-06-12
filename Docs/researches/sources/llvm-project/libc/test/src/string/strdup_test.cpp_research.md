# Research: sources/llvm-project/libc/test/src/string/strdup_test.cpp

## Purpose
Documents the LLVM libc unit test for `strdup`. The file verifies single-function string behavior, buffer termination, pointer return contracts, and edge cases around empty strings or embedded NULs through concrete assertions against `LIBC_NAMESPACE` entry points.

## Important APIs/Data Structures
- Primary subject: `strdup`.
- Test cases: `LlvmLibcStrDupTest.EmptyString`, `LlvmLibcStrDupTest.AnyString`, `LlvmLibcStrDupTest.NullPtr`.
- Fixtures/helpers/data structures: `LlvmLibcStrDupTest LIBC_NAMESPACE::testing::ErrnoCheckingTest`.
- Important invoked APIs/macros: `LIBC_NAMESPACE::strdup`.

## Control Flow
The test binary runs independent cases: LlvmLibcStrDupTest.EmptyString, LlvmLibcStrDupTest.AnyString, LlvmLibcStrDupTest.NullPtr. Each case builds local inputs, invokes the target API, and checks return values, modified buffers, errno, or side effects.

## Dependencies
- Includes: `src/string/strdup.h`, `test/UnitTest/ErrnoCheckingTest.h`, `test/UnitTest/Test.h`.
- Direct target/helper calls: `LIBC_NAMESPACE::strdup`.

## Integration Points
- Integrated by the CMake test declarations in or above `sources/llvm-project/libc/test/src/string`.

## Risks
- errno expectations can be platform- and kernel-version-sensitive, so failures may indicate wrapper translation or environment differences.
- String tests are sensitive to exact NUL placement, destination capacity, signed-char ordering, and pointer identity expectations.

## Test/Build Signals
- Assertion surface: ASSERT_ERRNO_SUCCESS, ASSERT_STREQ, ASSERT_EQ, ASSERT_NE.
- Uses `ErrnoCheckingTest` so errno success/failure is part of the signal.

# Research: sources/llvm-project/libc/test/src/string/strnlen_s_test.cpp

## Purpose
Documents the LLVM libc unit test for `strnlen_s, strnlen`. The file verifies single-function string behavior, buffer termination, pointer return contracts, and edge cases around empty strings or embedded NULs through concrete assertions against `LIBC_NAMESPACE` entry points.

## Important APIs/Data Structures
- Primary subject: `strnlen_s, strnlen`.
- Test cases: `LlvmLibcStrNLenSTest.NullPointerInput`, `LlvmLibcStrNLenSTest.EmptyString`, `LlvmLibcStrNLenSTest.OneCharacterString`, `LlvmLibcStrNLenSTest.ManyCharacterString`, `LlvmLibcStrNLenSTest.CharactersAfterNullTerminatorShouldNotBeIncluded`.
- Important invoked APIs/macros: `LIBC_NAMESPACE::strnlen_s`.

## Control Flow
The test binary runs independent cases: LlvmLibcStrNLenSTest.NullPointerInput, LlvmLibcStrNLenSTest.EmptyString, LlvmLibcStrNLenSTest.OneCharacterString, LlvmLibcStrNLenSTest.ManyCharacterString, LlvmLibcStrNLenSTest.CharactersAfterNullTerminatorShouldNotBeIncluded. Each case builds local inputs, invokes the target API, and checks return values, modified buffers, errno, or side effects.

## Dependencies
- Includes: `src/string/strnlen_s.h`, `test/UnitTest/Test.h`, `stddef.h`.
- Direct target/helper calls: `LIBC_NAMESPACE::strnlen_s`.

## Integration Points
- Integrated by the CMake test declarations in or above `sources/llvm-project/libc/test/src/string`.

## Risks
- String tests are sensitive to exact NUL placement, destination capacity, signed-char ordering, and pointer identity expectations.

## Test/Build Signals
- Assertion surface: ASSERT_EQ.

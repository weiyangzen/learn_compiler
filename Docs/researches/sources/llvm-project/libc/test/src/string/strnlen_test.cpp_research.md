# Research: sources/llvm-project/libc/test/src/string/strnlen_test.cpp

## Purpose
Documents the LLVM libc unit test for `strnlen`. The file verifies single-function string behavior, buffer termination, pointer return contracts, and edge cases around empty strings or embedded NULs through concrete assertions against `LIBC_NAMESPACE` entry points.

## Important APIs/Data Structures
- Primary subject: `strnlen`.
- Test cases: `LlvmLibcStrNLenTest.EmptyString`, `LlvmLibcStrNLenTest.OneCharacterString`, `LlvmLibcStrNLenTest.ManyCharacterString`, `LlvmLibcStrNLenTest.CharactersAfterNullTerminatorShouldNotBeIncluded`.
- Important invoked APIs/macros: `LIBC_NAMESPACE::strnlen`.

## Control Flow
The test binary runs independent cases: LlvmLibcStrNLenTest.EmptyString, LlvmLibcStrNLenTest.OneCharacterString, LlvmLibcStrNLenTest.ManyCharacterString, LlvmLibcStrNLenTest.CharactersAfterNullTerminatorShouldNotBeIncluded. Each case builds local inputs, invokes the target API, and checks return values, modified buffers, errno, or side effects.

## Dependencies
- Includes: `src/string/strnlen.h`, `test/UnitTest/Test.h`, `stddef.h`.
- Direct target/helper calls: `LIBC_NAMESPACE::strnlen`.

## Integration Points
- Integrated by the CMake test declarations in or above `sources/llvm-project/libc/test/src/string`.

## Risks
- String tests are sensitive to exact NUL placement, destination capacity, signed-char ordering, and pointer identity expectations.

## Test/Build Signals
- Assertion surface: ASSERT_EQ.

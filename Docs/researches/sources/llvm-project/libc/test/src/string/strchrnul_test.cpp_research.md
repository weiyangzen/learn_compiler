# Research: sources/llvm-project/libc/test/src/string/strchrnul_test.cpp

## Purpose
Documents the LLVM libc unit test for `strchrnul, strchr`. The file verifies single-function string behavior, buffer termination, pointer return contracts, and edge cases around empty strings or embedded NULs through concrete assertions against `LIBC_NAMESPACE` entry points.

## Important APIs/Data Structures
- Primary subject: `strchrnul, strchr`.
- Test cases: `LlvmLibcStrChrNulTest.FindsFirstCharacter`, `LlvmLibcStrChrNulTest.FindsMiddleCharacter`, `LlvmLibcStrChrNulTest.FindsLastCharacterThatIsNotNullTerminator`, `LlvmLibcStrChrNulTest.FindsNullTerminator`, `LlvmLibcStrChrNulTest.CharacterNotWithinStringShouldReturnNullTerminator`, `LlvmLibcStrChrNulTest.TheSourceShouldNotChange`, `LlvmLibcStrChrNulTest.ShouldFindFirstOfDuplicates`, `LlvmLibcStrChrNulTest.EmptyStringShouldOnlyMatchNullTerminator`.
- Important invoked APIs/macros: `LIBC_NAMESPACE::strchrnul`.

## Control Flow
The test binary runs independent cases: LlvmLibcStrChrNulTest.FindsFirstCharacter, LlvmLibcStrChrNulTest.FindsMiddleCharacter, LlvmLibcStrChrNulTest.FindsLastCharacterThatIsNotNullTerminator, LlvmLibcStrChrNulTest.FindsNullTerminator, LlvmLibcStrChrNulTest.CharacterNotWithinStringShouldReturnNullTerminator, LlvmLibcStrChrNulTest.TheSourceShouldNotChange, LlvmLibcStrChrNulTest.ShouldFindFirstOfDuplicates, LlvmLibcStrChrNulTest.EmptyStringShouldOnlyMatchNullTerminator. Each case builds local inputs, invokes the target API, and checks return values, modified buffers, errno, or side effects.

## Dependencies
- Includes: `src/string/strchrnul.h`, `test/UnitTest/Test.h`.
- Direct target/helper calls: `LIBC_NAMESPACE::strchrnul`.

## Integration Points
- Integrated by the CMake test declarations in or above `sources/llvm-project/libc/test/src/string`.

## Risks
- String tests are sensitive to exact NUL placement, destination capacity, signed-char ordering, and pointer identity expectations.

## Test/Build Signals
- Assertion surface: ASSERT_STREQ, ASSERT_EQ.

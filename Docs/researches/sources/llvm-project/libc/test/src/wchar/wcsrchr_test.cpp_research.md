# Research: sources/llvm-project/libc/test/src/wchar/wcsrchr_test.cpp

## Purpose
Checks `wcsrchr` last-match search behavior across first, middle, last, duplicate, null terminator, missing-character, empty-string, and null pointer crash cases.

## Important APIs/Data Structures
Primary libc calls under test or setup: `wcsrchr`. Uses wide-character buffers, `wchar_t` literals, pointer return checks, and null-terminated string invariants.

## Control Flow
Tests initialize fixed wide-character arrays, call the target string API, then check returned pointers, buffer contents, lengths, or comparison signs. The declared test cases are `FindsFirstCharacter`, `FindsMiddleCharacter`, `FindsLastCharacterThatIsNotNullTerminator`, `FindsNullTerminator`, `CharacterNotWithinStringShouldReturnNullptr`, `ShouldFindLastOfDuplicates`, `EmptyStringShouldOnlyMatchNullTerminator`, `NullptrCrash`.

## Dependencies
`"hdr/types/wchar_t.h"`, `"src/wchar/wcsrchr.h"`, `"test/UnitTest/Test.h"`. Additional local signals: contains death-test expectations for invalid pointer or signal behavior.

## Integration Points
Sits in the wchar string test layer, directly validating the public wide-string wrapper and its registration in the wchar CMake suite.

## Risks
Fixed buffer tests emphasize representative boundaries but cannot prove arbitrary overlap or allocation behavior unless explicitly covered. Death-test behavior may vary with build flags or signal handling configuration.

## Test/Build Signals
Test signal is 8 LLVM libc unit-test cases: `LlvmLibcWCSRChrTest.FindsFirstCharacter`, `LlvmLibcWCSRChrTest.FindsMiddleCharacter`, `LlvmLibcWCSRChrTest.FindsLastCharacterThatIsNotNullTerminator`, `LlvmLibcWCSRChrTest.FindsNullTerminator`, `LlvmLibcWCSRChrTest.CharacterNotWithinStringShouldReturnNullptr`, `LlvmLibcWCSRChrTest.ShouldFindLastOfDuplicates`, `LlvmLibcWCSRChrTest.EmptyStringShouldOnlyMatchNullTerminator`, `LlvmLibcWCSRChrTest.NullptrCrash`. Death-test support must be enabled for the invalid-pointer or signal checks.

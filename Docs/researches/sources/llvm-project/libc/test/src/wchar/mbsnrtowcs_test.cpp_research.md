# Research: sources/llvm-project/libc/test/src/wchar/mbsnrtowcs_test.cpp

## Purpose
Validates `mbsnrtowcs` conversion from bounded multibyte input to wide strings, including source limits, destination limits, null destination sizing, invalid encodings, errno, and null-check crash behavior.

## Important APIs/Data Structures
Primary libc calls under test or setup: `memset`, `mbsnrtowcs`. Uses `ErrnoCheckingTest` plus errno matchers or assertions to validate success and failure paths. Uses `mbstate_t` and libc multibyte state helpers to observe stateful UTF-8 conversion behavior.

## Control Flow
Tests feed representative UTF-8 byte or wide-character sequences through the conversion API with explicit length/state arguments, then check returned counts, converted code points or bytes, source-pointer advancement, state reset, and errno. The declared test cases are `OneByteOneChar`, `FourByteOneChar`, `MixedNumberOfBytes`, `ReadLessThanStringLength`, `InvalidFirstByte`, `InvalidMiddleByte`, `NullDestination`, `ErrnoChecks`, `NullptrCrash`.

## Dependencies
`"hdr/errno_macros.h"`, `"hdr/types/mbstate_t.h"`, `"hdr/types/wchar_t.h"`, `"src/__support/macros/null_check.h"`, `"src/__support/wchar/mbstate.h"`, `"src/string/memset.h"`, `"src/wchar/mbsnrtowcs.h"`, `"test/UnitTest/ErrnoCheckingTest.h"`, `"test/UnitTest/Test.h"`. Additional local signals: contains death-test expectations for invalid pointer or signal behavior.

## Integration Points
Sits in the wchar conversion test layer, tying public conversion APIs to `mbstate_t` state management and UTF-8 encoding expectations.

## Risks
Stateful conversion tests can miss bugs that only appear after unusual partial-sequence boundaries beyond the listed cases. Invalid encoding checks depend on consistent errno and state-reset behavior.

## Test/Build Signals
Test signal is 9 LLVM libc unit-test cases: `LlvmLibcMBSNRToWCSTest.OneByteOneChar`, `LlvmLibcMBSNRToWCSTest.FourByteOneChar`, `LlvmLibcMBSNRToWCSTest.MixedNumberOfBytes`, `LlvmLibcMBSNRToWCSTest.ReadLessThanStringLength`, `LlvmLibcMBSNRToWCSTest.InvalidFirstByte`, `LlvmLibcMBSNRToWCSTest.InvalidMiddleByte`, `LlvmLibcMBSNRToWCSTest.NullDestination`, `LlvmLibcMBSNRToWCSTest.ErrnoChecks`, `LlvmLibcMBSNRToWCSTest.NullptrCrash`. Errno assertions are part of the pass/fail contract. Death-test support must be enabled for the invalid-pointer or signal checks.

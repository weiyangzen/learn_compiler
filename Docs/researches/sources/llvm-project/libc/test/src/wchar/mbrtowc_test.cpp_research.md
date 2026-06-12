# Research: sources/llvm-project/libc/test/src/wchar/mbrtowc_test.cpp

## Purpose
Validates `mbrtowc` for UTF-8 decoding into `wchar_t`, stateful partial sequences, null destination/string behavior, invalid byte sequences, and invalid conversion state.

## Important APIs/Data Structures
Primary libc calls under test or setup: `mbrtowc`, `memset`. Uses `ErrnoCheckingTest` plus errno matchers or assertions to validate success and failure paths. Uses `mbstate_t` and libc multibyte state helpers to observe stateful UTF-8 conversion behavior.

## Control Flow
Tests feed representative UTF-8 byte or wide-character sequences through the conversion API with explicit length/state arguments, then check returned counts, converted code points or bytes, source-pointer advancement, state reset, and errno. The declared test cases are `OneByte`, `TwoByte`, `ThreeByte`, `FourByte`, `InvalidByte`, `InvalidMultiByte`, `InvalidLastByte`, `ValidTwoByteWithExtraRead`, `TwoValidTwoBytes`, `NullString`, `NullDest`, `InvalidMBState`.

## Dependencies
`"hdr/errno_macros.h"`, `"hdr/types/mbstate_t.h"`, `"hdr/types/wchar_t.h"`, `"src/__support/wchar/mbstate.h"`, `"src/string/memset.h"`, `"src/wchar/mbrtowc.h"`, `"test/UnitTest/ErrnoCheckingTest.h"`, `"test/UnitTest/Test.h"`.

## Integration Points
Sits in the wchar conversion test layer, tying public conversion APIs to `mbstate_t` state management and UTF-8 encoding expectations.

## Risks
Stateful conversion tests can miss bugs that only appear after unusual partial-sequence boundaries beyond the listed cases. Invalid encoding checks depend on consistent errno and state-reset behavior.

## Test/Build Signals
Test signal is 12 LLVM libc unit-test cases: `LlvmLibcMBRToWCTest.OneByte`, `LlvmLibcMBRToWCTest.TwoByte`, `LlvmLibcMBRToWCTest.ThreeByte`, `LlvmLibcMBRToWCTest.FourByte`, `LlvmLibcMBRToWCTest.InvalidByte`, `LlvmLibcMBRToWCTest.InvalidMultiByte`, `LlvmLibcMBRToWCTest.InvalidLastByte`, `LlvmLibcMBRToWCTest.ValidTwoByteWithExtraRead`, `LlvmLibcMBRToWCTest.TwoValidTwoBytes`, `LlvmLibcMBRToWCTest.NullString`, `LlvmLibcMBRToWCTest.NullDest`, `LlvmLibcMBRToWCTest.InvalidMBState`. Errno assertions are part of the pass/fail contract.

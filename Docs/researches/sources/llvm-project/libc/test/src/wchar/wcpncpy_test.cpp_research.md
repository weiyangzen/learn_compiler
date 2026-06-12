# Research: sources/llvm-project/libc/test/src/wchar/wcpncpy_test.cpp

## Purpose
Checks `wcpncpy` bounded copy semantics, returned pointer, null padding, partial copies, no-copy behavior, and explicit null pointer crash expectations.

## Important APIs/Data Structures
Primary libc calls under test or setup: `wcpncpy`. Uses wide-character buffers, `wchar_t` literals, pointer return checks, and null-terminated string invariants.

## Control Flow
Tests initialize fixed wide-character arrays, call the target string API, then check returned pointers, buffer contents, lengths, or comparison signs. The declared test cases are `EmptySrc`, `Untouched`, `CopyOne`, `CopyNull`, `CopyPastSrc`, `CopyTwoNoNull`, `CopyTwoWithNull`, `CopyAndFill`, `NullptrCrash`.

## Dependencies
`"hdr/types/wchar_t.h"`, `"src/wchar/wcpncpy.h"`, `"test/UnitTest/Test.h"`. Additional local signals: contains death-test expectations for invalid pointer or signal behavior.

## Integration Points
Sits in the wchar string test layer, directly validating the public wide-string wrapper and its registration in the wchar CMake suite.

## Risks
Fixed buffer tests emphasize representative boundaries but cannot prove arbitrary overlap or allocation behavior unless explicitly covered. Death-test behavior may vary with build flags or signal handling configuration.

## Test/Build Signals
Test signal is 9 LLVM libc unit-test cases: `LlvmLibcWCPNCpyTest.EmptySrc`, `LlvmLibcWCPNCpyTest.Untouched`, `LlvmLibcWCPNCpyTest.CopyOne`, `LlvmLibcWCPNCpyTest.CopyNull`, `LlvmLibcWCPNCpyTest.CopyPastSrc`, `LlvmLibcWCPNCpyTest.CopyTwoNoNull`, `LlvmLibcWCPNCpyTest.CopyTwoWithNull`, `LlvmLibcWCPNCpyTest.CopyAndFill`, `LlvmLibcWCPNCpyTest.NullptrCrash`. Death-test support must be enabled for the invalid-pointer or signal checks.

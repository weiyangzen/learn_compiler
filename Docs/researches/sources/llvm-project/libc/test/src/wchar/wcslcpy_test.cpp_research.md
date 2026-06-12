# Research: sources/llvm-project/libc/test/src/wchar/wcslcpy_test.cpp

## Purpose
Checks `wcslcpy` size-bounded copy semantics, returned source length, zero-size behavior, truncation, and no-copy after source null.

## Important APIs/Data Structures
Primary libc calls under test or setup: `wcslcpy`. Uses wide-character buffers, `wchar_t` literals, pointer return checks, and null-terminated string invariants.

## Control Flow
Tests initialize fixed wide-character arrays, call the target string API, then check returned pointers, buffer contents, lengths, or comparison signs. The declared test cases are `BiggerSource`, `CopyZero`, `SmallerSource`, `DoesNotCopyAfterNull`.

## Dependencies
`"hdr/types/size_t.h"`, `"hdr/types/wchar_t.h"`, `"src/wchar/wcslcpy.h"`, `"test/UnitTest/Test.h"`.

## Integration Points
Sits in the wchar string test layer, directly validating the public wide-string wrapper and its registration in the wchar CMake suite.

## Risks
Fixed buffer tests emphasize representative boundaries but cannot prove arbitrary overlap or allocation behavior unless explicitly covered.

## Test/Build Signals
Test signal is 4 LLVM libc unit-test cases: `LlvmLibcWCSLCpyTest.BiggerSource`, `LlvmLibcWCSLCpyTest.CopyZero`, `LlvmLibcWCSLCpyTest.SmallerSource`, `LlvmLibcWCSLCpyTest.DoesNotCopyAfterNull`.

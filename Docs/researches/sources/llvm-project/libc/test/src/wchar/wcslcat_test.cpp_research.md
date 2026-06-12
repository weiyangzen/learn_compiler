# Research: sources/llvm-project/libc/test/src/wchar/wcslcat_test.cpp

## Purpose
Checks `wcslcat` size-bounded append semantics, returned total length, truncation behavior, and preservation of bytes after the terminator.

## Important APIs/Data Structures
Primary libc calls under test or setup: `wcslcat`. Uses wide-character buffers, `wchar_t` literals, pointer return checks, and null-terminated string invariants.

## Control Flow
Tests initialize fixed wide-character arrays, call the target string API, then check returned pointers, buffer contents, lengths, or comparison signs. The declared test cases are `TooBig`, `Smaller`, `SmallerNoOverwriteAfter0`.

## Dependencies
`"hdr/types/size_t.h"`, `"hdr/types/wchar_t.h"`, `"src/wchar/wcslcat.h"`, `"test/UnitTest/Test.h"`.

## Integration Points
Sits in the wchar string test layer, directly validating the public wide-string wrapper and its registration in the wchar CMake suite.

## Risks
Fixed buffer tests emphasize representative boundaries but cannot prove arbitrary overlap or allocation behavior unless explicitly covered.

## Test/Build Signals
Test signal is 3 LLVM libc unit-test cases: `LlvmLibcWCSLCatTest.TooBig`, `LlvmLibcWCSLCatTest.Smaller`, `LlvmLibcWCSLCatTest.SmallerNoOverwriteAfter0`.

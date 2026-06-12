# Research: sources/llvm-project/lldb/test/API/lang/cpp/limit-debug-info/derived.cpp

## Purpose
- C++ fixture source compiled as an inferior program or support translation unit for an LLDB API test.

## Important APIs and Data Structures
- Includes: `"derived.h"`.
- Functions/methods seen: `Foo`, `Foo2`.
- Notable variables/data members detected: `foo1`, `foo2`, `foo2_1`, `foo2_2`.

## Control Flow
- Control flow is provided through the declared/defined helper functions and methods invoked by sibling fixture files or debugger expressions.

## Dependencies
- Direct textual dependencies are the included headers listed above.
- Local included files from the listed set: `derived.h`.
- Sibling listed files in this fixture: `base.h`, `base.cpp`, `main.cpp`, `derived.h`, `Makefile`, `TestWithLimitDebugInfo.py`.

## Integration Points
- Compiled by the local Makefile/test harness and then debugged by the sibling Python LLDB API test.

## Risks
- Changing includes or declarations may affect module/PCH construction and type completion in sibling tests.

## Test and Build Signals
- Build success and the ability to stop in this source are the baseline signals.
- Debug info should expose the listed functions/types to LLDB commands or API queries.

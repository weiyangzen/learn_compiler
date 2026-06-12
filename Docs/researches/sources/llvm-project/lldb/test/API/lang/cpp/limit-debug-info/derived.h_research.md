# Research: sources/llvm-project/lldb/test/API/lang/cpp/limit-debug-info/derived.h

## Purpose
- Header fixture that declares C++ types, templates, functions, or module/PCH content used by sibling LLDB API tests.
- Exercises type/debug-info handling for `Foo`, `Foo2`.

## Important APIs and Data Structures
- Includes: `"base.h"`.
- Namespaces: `ns`.
- Types/classes: `Foo`, `Foo2`.
- Functions/methods seen: `Foo`, `Foo2`.
- Notable variables/data members detected: `a`, `ns`, `foo1`, `foo2`, `foo2_1`, `foo2_2`.

## Control Flow
- Control flow is provided through the declared/defined helper functions and methods invoked by sibling fixture files or debugger expressions.
- Breakpoint-oriented source markers include `x = rhs.x; // break1`, `x = rhs.x; // break2`.

## Dependencies
- Direct textual dependencies are the included headers listed above.
- Local included files from the listed set: `base.h`.
- Sibling listed files in this fixture: `base.h`, `base.cpp`, `main.cpp`, `derived.cpp`, `Makefile`, `TestWithLimitDebugInfo.py`.

## Integration Points
- Included by sibling C++ sources or configured as module/PCH input so LLDB can import or complete its declarations.
- Line comments provide stable locations for `line_number`, regex breakpoint, or source-breakpoint helpers in the Python tests.

## Risks
- Moving or rewriting breakpoint marker comments can desynchronize Python tests from the intended stop location.
- The fixture targets nuanced C++ debug-info behavior; compiler, ABI, or DWARF emission changes can alter LLDB-visible types/values.
- Changing includes or declarations may affect module/PCH construction and type completion in sibling tests.

## Test and Build Signals
- Successful inclusion/import/PCH generation is the baseline build signal.
- Debugger stops at marked lines and sibling tests can inspect the expected variables, types, or expressions.
- Debug info should expose the listed functions/types to LLDB commands or API queries.

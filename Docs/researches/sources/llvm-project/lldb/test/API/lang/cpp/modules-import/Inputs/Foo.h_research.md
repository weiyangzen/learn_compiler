# Research: sources/llvm-project/lldb/test/API/lang/cpp/modules-import/Inputs/Foo.h

## Purpose
- Header fixture that declares C++ types, templates, functions, or module/PCH content used by sibling LLDB API tests.
- Exercises type/debug-info handling for `Foo`.

## Important APIs and Data Structures
- Types/classes: `Foo`.
- Notable variables/data members detected: `Foo`.

## Control Flow
- The file contributes declarations or definitions consumed by the companion test without complex local runtime branching.

## Dependencies
- Sibling listed files in this fixture: `Bar.h`.

## Integration Points
- Included by sibling C++ sources or configured as module/PCH input so LLDB can import or complete its declarations.

## Risks
- Because this is a debugger fixture, small source simplifications can remove the debug-info shape the test is intended to exercise.

## Test and Build Signals
- Successful inclusion/import/PCH generation is the baseline build signal.
- Debug info should expose the listed functions/types to LLDB commands or API queries.

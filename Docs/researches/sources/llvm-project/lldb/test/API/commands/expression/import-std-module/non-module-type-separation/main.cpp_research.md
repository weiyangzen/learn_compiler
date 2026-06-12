# Research: sources/llvm-project/lldb/test/API/commands/expression/import-std-module/non-module-type-separation/main.cpp

## Purpose
Create a std::vector of a class from debug info with one element. And that class has a std::vector of integers that comes from the C++ module. It contains breakpoint or inline-test markers used by Python harnesses, and materializes standard-library types for expression evaluation or module import.

## Important APIs/Data Structures
- `include/import <vector>`
- `type DbgInfoClass`
- `type from`
- `type has`
- `function main()`
- `global ints`
- `global a`
- `global dbg_info_vec`

## Control Flow
program entry initializes the fixture state and reaches comments used as breakpoints

## Dependencies
- `header <vector>`
- `standard type std::vector`

## Integration Points
The source is compiled or interpreted by sibling test harness files in the listed subset: `Makefile`, `TestNonModuleTypeSeparation.py`. Its symbols, comments, macros, and debug info are the inputs that LLDB expression, completion, formatter, or module-import tests inspect.

## Risks
- Breakpoint text and inline `%self` comments are part of the test contract; editing them can break Python harness lookup or inline-test execution.
- Standard-library layout and debug-info content vary by implementation, so tests must preserve expected observable operations rather than private ABI details unless that is the point.

## Test and Build Signals
breakpoint/inline markers: `return 0; // Set break point at this line.`. contains an executable `main` fixture. callable/inspectable functions include `main`.

## Source Notes
- Lines: 18; bytes: 453.

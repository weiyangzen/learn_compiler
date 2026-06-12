# Research: sources/llvm-project/lldb/test/API/functionalities/breakpoint/step_over_breakpoint/main.cpp

## Purpose
- This fixture source supports LLDB breakpoint functionality coverage for step over breakpoint.
- It provides executable/debug symbols `func`, `main`.
- Comments, symbol names, or trap calls mark source locations that adjacent Python tests use for breakpoint binding.

## Important APIs/Data Structures
- Functions/symbols: `func`, `main`.

## Control Flow
- `main` is the inferior entry point and sequences simple statements or helper calls to produce deterministic line-table and stop locations.
- Helper symbols are called or referenced so LLDB can test lookup by name, overload, header path, inline site, exception, or scripted resolver behavior.

## Dependencies
- Compiled through the sibling Makefile and linked as the inferior program for the adjacent LLDB API test.

## Integration Points
- Used by the adjacent Python test as the inferior executable or compilation unit whose symbols, source paths, and line entries are queried by LLDB.
- Breakpoint marker lines include `int a = 0; // breakpoint_1`, `int b = func(); // breakpoint_2`, `a = b + func(); // breakpoint_3`, `return 0; // breakpoint_4`.

## Risks
- Changing marker text, line layout, or function names can invalidate file/line/name breakpoint assertions.

## Test and Build Signals
- Build signal: fixture compiles via its Makefile; test signal: the paired LLDB API test stops at expected source lines, symbols, or trap instructions.

# Research: sources/llvm-project/lldb/test/API/tools/lldb-dap/stackTrace/subtleFrames/main.cpp

## Purpose
C++ std::function callback fixture used to verify user frames amid library wrapper frames.

## Important APIs/Data Structures
Functions/declarations: `greet`, `main`.
Includes: `<functional>`, `<iostream>`.
Breakpoint comments are part of the test contract for line lookup.

## Control Flow
Program execution begins in `main`, reaches the labeled statements or calls helper functions, and exits with a deterministic status/value for debugger assertions.

## Dependencies
- header <functional>
- header <iostream>
- C++ standard library function wrapper support

## Integration Points
Compiled into the local `a.out` or support library consumed by the adjacent lldb-dap test; comments and symbols are referenced by `line_number`, breakpoints, stack frames, variables, or output checks.

## Risks
Small fixture edits can move breakpoint lines or change symbol names expected by the adjacent test.

## Test and Build Signals
- Build success plus stable debug symbols/line tables are the primary signals; adjacent Python tests provide runtime assertions.
- Program stdout is also part of some assertions.

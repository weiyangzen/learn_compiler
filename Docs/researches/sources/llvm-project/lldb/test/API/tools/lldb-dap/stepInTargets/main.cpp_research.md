# Research: sources/llvm-project/lldb/test/API/tools/lldb-dap/stepInTargets/main.cpp

## Purpose
C++ call-expression fixture with `foo(funcA(), funcB())` to expose multiple step-in targets.

## Important APIs/Data Structures
Functions/declarations: `foo`, `funcA`, `funcB`, `main`.
Breakpoint comments are part of the test contract for line lookup.

## Control Flow
Program execution begins in `main`, reaches the labeled statements or calls helper functions, and exits with a deterministic status/value for debugger assertions.

## Dependencies
- LLDB API test harness and local fixture build products

## Integration Points
Compiled into the local `a.out` or support library consumed by the adjacent lldb-dap test; comments and symbols are referenced by `line_number`, breakpoints, stack frames, variables, or output checks.

## Risks
Small fixture edits can move breakpoint lines or change symbol names expected by the adjacent test.

## Test and Build Signals
- Build success plus stable debug symbols/line tables are the primary signals; adjacent Python tests provide runtime assertions.

# Research: sources/llvm-project/lldb/test/API/tools/lldb-dap/stackTraceCompilerGeneratedCode/main.c

## Purpose
C fixture with a normal call followed by `#line 0` code to model compiler-generated line information.

## Important APIs/Data Structures
Functions/declarations: `bar`, `at_line_zero`, `foo`, `main`.
Breakpoint comments are part of the test contract for line lookup.

## Control Flow
Program execution begins in `main`, reaches the labeled statements or calls helper functions, and exits with a deterministic status/value for debugger assertions.

## Dependencies
- LLDB API test harness and local fixture build products

## Integration Points
Compiled into the local `a.out` or support library consumed by the adjacent lldb-dap test; comments and symbols are referenced by `line_number`, breakpoints, stack frames, variables, or output checks.

## Risks
Debug-info attributes and artificial line directives are intentional; compiler changes can alter the observed frames.

## Test and Build Signals
- Build success plus stable debug symbols/line tables are the primary signals; adjacent Python tests provide runtime assertions.

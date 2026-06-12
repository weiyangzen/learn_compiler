# Research: sources/llvm-project/lldb/test/API/tools/lldb-dap/stopped-events/main.cpp

## Purpose
Threaded C++ fixture synchronizing two threads so both can hit the same breakpoint location.

## Important APIs/Data Structures
Functions/declarations: `my_add`, `do_test`, `main`.
Includes: `"pseudo_barrier.h"`, `<thread>`.
Breakpoint comments are part of the test contract for line lookup.

## Control Flow
Program execution begins in `main`, reaches the labeled statements or calls helper functions, and exits with a deterministic status/value for debugger assertions.

## Dependencies
- header "pseudo_barrier.h"
- header <thread>
- C++ thread runtime

## Integration Points
Compiled into the local `a.out` or support library consumed by the adjacent lldb-dap test; comments and symbols are referenced by `line_number`, breakpoints, stack frames, variables, or output checks.

## Risks
Thread behavior can be scheduling-sensitive.

## Test and Build Signals
- Build success plus stable debug symbols/line tables are the primary signals; adjacent Python tests provide runtime assertions.

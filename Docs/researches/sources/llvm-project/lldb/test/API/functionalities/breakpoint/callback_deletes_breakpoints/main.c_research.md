# Research: sources/llvm-project/lldb/test/API/functionalities/breakpoint/callback_deletes_breakpoints/main.c

## Purpose
- This fixture source supports LLDB breakpoint functionality coverage for callback deletes breakpoints.
- It provides executable/debug symbols `do_something`, `main`.
- Comments, symbol names, or trap calls mark source locations that adjacent Python tests use for breakpoint binding.

## Important APIs/Data Structures
- Includes: `#include <stdio.h>`.
- Functions/symbols: `do_something`, `main`.
- Runtime calls and behavior anchors: `printf`.

## Control Flow
- `main` is the inferior entry point and sequences simple statements or helper calls to produce deterministic line-table and stop locations.
- Helper symbols are called or referenced so LLDB can test lookup by name, overload, header path, inline site, exception, or scripted resolver behavior.

## Dependencies
- Compiled through the sibling Makefile and linked as the inferior program for the adjacent LLDB API test.
- Header dependencies come from `#include <stdio.h>`.

## Integration Points
- Used by the adjacent Python test as the inferior executable or compilation unit whose symbols, source paths, and line entries are queried by LLDB.
- Breakpoint marker lines include `printf("Set a breakpoint here.\n");`.

## Risks
- Changing marker text, line layout, or function names can invalidate file/line/name breakpoint assertions.

## Test and Build Signals
- Build signal: fixture compiles via its Makefile; test signal: the paired LLDB API test stops at expected source lines, symbols, or trap instructions.

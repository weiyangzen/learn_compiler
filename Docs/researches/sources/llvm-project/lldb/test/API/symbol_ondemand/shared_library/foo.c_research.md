# Research: sources/llvm-project/lldb/test/API/symbol_ondemand/shared_library/foo.c

## Purpose
- Provides a C inferior/fixture source for adjacent LLDB API tests in `sources/llvm-project/lldb/test/API/symbol_ondemand/shared_library`.

## Important APIs/Data Structures
- Includes `stdio.h`.
- Functions declared/defined include `foo`.
- Important variables or fixture data include `global_foo`.

## Control Flow
- Control flow is deliberately minimal so the debugger test can focus on LLDB behavior instead of application logic.

## Dependencies
- Depends on standard/library headers listed above and any LLDB test helper header included locally.

## Integration Points
- Built by the sibling Makefile or LLDB default test rules and loaded as the inferior program for Python-side assertions.

## Risks
- Changing variable names, function names, comments used as breakpoints, or wait behavior can break Python tests that locate symbols, source lines, or process states by exact fixture shape.

## Test and Build Signals
- Build signal is successful compilation by the LLDB API test harness. Runtime signal is the adjacent Python test reaching expected breakpoints, symbols, values, watchpoints, or process output.

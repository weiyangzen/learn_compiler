# Research: sources/llvm-project/lldb/test/API/source-manager/artificial_location.cpp

## Purpose
- Provides a C++ inferior/fixture source for adjacent LLDB API tests in `sources/llvm-project/lldb/test/API/source-manager`.
- The executable entry point is `main`, giving the Python test a predictable launch, attach, breakpoint, or stepping target.

## Important APIs/Data Structures
- Includes `artificial_location.h`.
- Functions declared/defined include `A::foo`, `main`.

## Control Flow
- Control ultimately returns from fixture functions to provide deterministic stop/exit behavior for the debugger test.

## Dependencies
- Depends on standard/library headers listed above and any LLDB test helper header included locally.

## Integration Points
- Built by the sibling Makefile or LLDB default test rules and loaded as the inferior program for Python-side assertions.

## Risks
- Changing variable names, function names, comments used as breakpoints, or wait behavior can break Python tests that locate symbols, source lines, or process states by exact fixture shape.

## Test and Build Signals
- Build signal is successful compilation by the LLDB API test harness. Runtime signal is the adjacent Python test reaching expected breakpoints, symbols, values, watchpoints, or process output.

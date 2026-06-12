# Research: sources/llvm-project/lldb/test/API/symbol_ondemand/shared_library/shared.c

## Purpose
- Provides a C inferior/fixture source for adjacent LLDB API tests in `sources/llvm-project/lldb/test/API/symbol_ondemand/shared_library`.
- Line comments expose test anchors or scenario notes such as `Set breakpoint 0 here.`.
- The executable entry point is `main`, giving the Python test a predictable launch, attach, breakpoint, or stepping target.

## Important APIs/Data Structures
- Includes `foo.h`, `stdio.h`.
- Functions declared/defined include `main`.
- Important variables or fixture data include `global_shared`.

## Control Flow
- Comments mark breakpoint locations consumed by Python `line_number` lookups.
- Control ultimately returns from fixture functions to provide deterministic stop/exit behavior for the debugger test.

## Dependencies
- Depends on standard/library headers listed above and any LLDB test helper header included locally.

## Integration Points
- Built by the sibling Makefile or LLDB default test rules and loaded as the inferior program for Python-side assertions.
- Participates in multi-file/shared-library fixture wiring through local headers or external declarations.

## Risks
- Changing variable names, function names, comments used as breakpoints, or wait behavior can break Python tests that locate symbols, source lines, or process states by exact fixture shape.

## Test and Build Signals
- Build signal is successful compilation by the LLDB API test harness. Runtime signal is the adjacent Python test reaching expected breakpoints, symbols, values, watchpoints, or process output.

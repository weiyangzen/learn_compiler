# Research: sources/llvm-project/lldb/test/API/riscv/step/main.c

## Purpose
- Provides a C inferior/fixture source for adjacent LLDB API tests in `sources/llvm-project/lldb/test/API/riscv/step`.
- Line comments expose test anchors or scenario notes such as `This atomic sequence implements a copy-and-swap function. This test should`, `stop at the first instruction, and after step instruction, we should stop`, `at the end of the sequence (on the ret instruction).`.
- The executable entry point is `main`, giving the Python test a predictable launch, attach, breakpoint, or stepping target.

## Important APIs/Data Structures
- Functions declared/defined include `__attribute__`, `main`.

## Control Flow
- Control flow is deliberately minimal so the debugger test can focus on LLDB behavior instead of application logic.

## Dependencies
- Depends on the compiler and LLDB test-suite build rules.

## Integration Points
- Built by the sibling Makefile or LLDB default test rules and loaded as the inferior program for Python-side assertions.

## Risks
- Changing variable names, function names, comments used as breakpoints, or wait behavior can break Python tests that locate symbols, source lines, or process states by exact fixture shape.

## Test and Build Signals
- Build signal is successful compilation by the LLDB API test harness. Runtime signal is the adjacent Python test reaching expected breakpoints, symbols, values, watchpoints, or process output.

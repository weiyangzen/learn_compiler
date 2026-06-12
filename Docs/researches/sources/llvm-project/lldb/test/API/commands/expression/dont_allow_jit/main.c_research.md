# Research: sources/llvm-project/lldb/test/API/commands/expression/dont_allow_jit/main.c

## Purpose
C/Objective-C fixture for the `dont_allow_jit` LLDB expression test scenario. It contains breakpoint or inline-test markers used by Python harnesses.

## Important APIs/Data Structures
- `include/import <stdio.h>`
- `function call_me()`
- `function printf()`
- `function main()`
- `global test_var`

## Control Flow
program entry initializes the fixture state and reaches comments used as breakpoints helper functions provide callable targets or observable values for expression evaluation

## Dependencies
- `header <stdio.h>`

## Integration Points
The source is compiled or interpreted by sibling test harness files in the listed subset: `Makefile`, `TestAllowJIT.py`. Its symbols, comments, macros, and debug info are the inputs that LLDB expression, completion, formatter, or module-import tests inspect.

## Risks
- Breakpoint text and inline `%self` comments are part of the test contract; editing them can break Python harness lookup or inline-test execution.

## Test and Build Signals
breakpoint/inline markers: `printf ("Set a breakpoint here: %d.\n", test_var);`. contains an executable `main` fixture. callable/inspectable functions include `call_me`, `printf`, `main`.

## Source Notes
- Lines: 16; bytes: 207.

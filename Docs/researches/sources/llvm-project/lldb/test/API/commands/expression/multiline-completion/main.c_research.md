# Research: sources/llvm-project/lldb/test/API/commands/expression/multiline-completion/main.c

## Purpose
This function should always only have a single local variable and no parameters. It contains breakpoint or inline-test markers used by Python harnesses.

## Important APIs/Data Structures
- `function single_local_func()`
- `function main()`
- `global only_local`
- `global to_complete`

## Control Flow
program entry initializes the fixture state and reaches comments used as breakpoints helper functions provide callable targets or observable values for expression evaluation

## Dependencies
- No external headers are included; it depends mainly on compiler-generated debug info and the LLDB harness.

## Integration Points
The source is compiled or interpreted by sibling test harness files in the listed subset: `Makefile`, `TestMultilineCompletion.py`. Its symbols, comments, macros, and debug info are the inputs that LLDB expression, completion, formatter, or module-import tests inspect.

## Risks
- Breakpoint text and inline `%self` comments are part of the test contract; editing them can break Python harness lookup or inline-test execution.

## Test and Build Signals
breakpoint/inline markers: `return only_local; // break in single_local_func`. contains an executable `main` fixture. callable/inspectable functions include `single_local_func`, `main`.

## Source Notes
- Lines: 12; bytes: 296.

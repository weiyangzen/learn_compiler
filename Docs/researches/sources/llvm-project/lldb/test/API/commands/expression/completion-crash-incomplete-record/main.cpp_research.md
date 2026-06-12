# Research: sources/llvm-project/lldb/test/API/commands/expression/completion-crash-incomplete-record/main.cpp

## Purpose
C++ fixture for the `completion-crash-incomplete-record` LLDB expression test scenario. It contains breakpoint or inline-test markers used by Python harnesses, and exposes templates or specializations to LLDB expression parsing.

## Important APIs/Data Structures
- `type F`
- `type T`
- `type unique_ptr`
- `template <class T>`
- `function F()`
- `function unique_ptr()`
- `function main()`
- `global i`

## Control Flow
program entry initializes the fixture state and reaches comments used as breakpoints helper functions provide callable targets or observable values for expression evaluation inline `%self` directives execute LLDB Python assertions from source comments

## Dependencies
- No external headers are included; it depends mainly on compiler-generated debug info and the LLDB harness.

## Integration Points
The source is compiled or interpreted by sibling test harness files in the listed subset: `TestCompletionCrashIncompleteRecord.py`. Its symbols, comments, macros, and debug info are the inputs that LLDB expression, completion, formatter, or module-import tests inspect.

## Risks
- Breakpoint text and inline `%self` comments are part of the test contract; editing them can break Python harness lookup or inline-test execution.
- Template, typedef, and imported declaration shape is intentional; simplification can hide Clang importer/codegen regressions.

## Test and Build Signals
breakpoint/inline markers: `unique_ptr() : i() {//%self.dbg.GetCommandInterpreter().HandleCompletion("e ", len("e "), 0, -1, lldb.SBStringList())`. contains an executable `main` fixture. callable/inspectable functions include `F`, `unique_ptr`, `main`.

## Source Notes
- Lines: 12; bytes: 249.

# Research: sources/llvm-project/lldb/test/API/commands/expression/deleting-implicit-copy-constructor/main.cpp

## Purpose
No copy constructor but a move constructor means we have an implicitly deleted copy constructor (C++11 [class.copy]p7, p18). This field indirectly deletes the implicit copy constructor. Completing in the constructor or constructing the class will cause Sema to declare the special members of IndirectlyDeletedCopyCstr. It contains breakpoint or inline-test markers used by Python harnesses.

## Important APIs/Data Structures
- `type NoCopyCstr`
- `type IndirectlyDeletedCopyCstr`
- `function NoCopyCstr()`
- `function IndirectlyDeletedCopyCstr()`
- `function main()`
- `global field`

## Control Flow
program entry initializes the fixture state and reaches comments used as breakpoints helper functions provide callable targets or observable values for expression evaluation inline `%self` directives execute LLDB Python assertions from source comments

## Dependencies
- No external headers are included; it depends mainly on compiler-generated debug info and the LLDB harness.

## Integration Points
The source is compiled or interpreted by sibling test harness files in the listed subset: `TestDeletingImplicitCopyConstructor.py`. Its symbols, comments, macros, and debug info are the inputs that LLDB expression, completion, formatter, or module-import tests inspect.

## Risks
- Breakpoint text and inline `%self` comments are part of the test contract; editing them can break Python harness lookup or inline-test execution.

## Test and Build Signals
breakpoint/inline markers: `IndirectlyDeletedCopyCstr() { //%self.expect_expr("IndirectlyDeletedCopyCstr x; 1+1", result_type="int", result_value="2`; `%self.dbg.GetCommandInterpreter().HandleCompletion("e ", len("e "), 0, -1, lldb.SBStringList())`. contains an executable `main` fixture. callable/inspectable functions include `NoCopyCstr`, `IndirectlyDeletedCopyCstr`, `main`.

## Source Notes
- Lines: 21; bytes: 930.

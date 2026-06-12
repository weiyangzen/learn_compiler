# Research: sources/llvm-project/lldb/include/lldb/Expression/REPL.h

## Purpose
Declares the base REPL delegate used to run language-specific interactive expression sessions inside LLDB.

## Important APIs/Data Structures
`REPL` derives from `IOHandlerDelegate` and LLVM extensible RTTI. Important APIs include `GetIOHandler`, `RunLoop`, IO handler callbacks, indentation/source helpers, `DoInitialization`, `SourceIsComplete`, `GetLanguage`, and option groups for result display.

## Control Flow
A target owns a REPL instance. `RunLoop` drives an IO handler, which collects lines, checks source completeness, computes indentation, may initialize language state, evaluates input in the target, and displays results according to format/value-object options.

## Dependencies
Includes `IOHandler`, option groups for format/value display, `Target`, and LLVM extensible RTTI.

## Integration Points
Connects command-line editing and IO handling to language expression evaluators and target execution. Derived REPLs provide language-specific source naming, indentation, completion, and evaluation.

## Risks
Multi-line completeness and indentation are language-specific and easy to get wrong. REPL state must remain coherent across interrupts, initialization failure, and target changes.

## Test/Build Signals
Tests should drive IO handler callbacks, indentation calculation, incomplete/complete source boundaries, interrupt behavior, and display option propagation.

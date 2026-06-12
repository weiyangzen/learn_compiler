# Research: sources/llvm-project/lldb/source/Plugins/REPL/Clang/ClangREPL.h

## Purpose
Declares `ClangREPL`, a C-family REPL implementation built on LLDB's `REPL` base class.

## Important APIs and Data Structures
Important APIs include plugin lifecycle methods, `CreateInstance`, `DoInitialization`, source-file naming, indentation/completeness hooks, `GetLanguage`, `PrintOneVariable`, and `CompleteCode`. It stores the selected `LanguageType` and a regex for implicit expression result variables.

## Control Flow
The REPL framework constructs the class for a target/language, then repeatedly asks it for source-completeness, indentation, printing, completion, and language metadata while executing REPL input.

## Dependencies
Depends on `lldb/Expression/REPL.h`, `Target`, `Debugger`, `ExpressionVariable`, `CompletionRequest`, `StringList`, and LLDB regex support through the base includes.

## Integration Points
Integrates the Clang expression system with LLDB's generic REPL interface for C, C++, Objective-C, and Objective-C++ language modes.

## Risks
Several behavior hooks are intentionally minimal or unimplemented. Source completeness always accepts nonempty input, indentation returns invalid, and completion is empty, so user experience depends on future work or base behavior.

## Test/Build Signals
Build signals include LLVM RTTI support and override compatibility. Tests should create a target-backed REPL, verify language retention, avoid duplicate implicit result printing, and check incomplete input behavior.

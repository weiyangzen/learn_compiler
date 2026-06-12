# Research: sources/llvm-project/lldb/source/Plugins/REPL/Clang/ClangREPL.cpp

## Purpose
Implements the Clang REPL plugin registration and basic REPL behavior for C-family languages.

## Important APIs and Data Structures
Key functions are `Initialize`, `Terminate`, `CreateInstance`, `GetSourceFileBasename`, `SourceIsComplete`, `GetDesiredIndentation`, `GetLanguage`, `PrintOneVariable`, and `CompleteCode`. It uses `LanguageSet` for registration and a regex matching `$<number>` implicit result variables.

## Control Flow
Initialization registers the plugin for C, C89, C99, C11, C++, C++03/11/14, ObjC, and ObjC++. Creation requires a target, constructs `ClangREPL`, stores it on the target, and returns it. Printing skips automatic expression result variables, locks the output stream, dumps the value object, and reports dump errors inline.

## Dependencies
Depends on `PluginManager`, `Debugger`, `ExpressionVariable`, and LLDB stream/value object support.

## Integration Points
Connects LLDB plugin discovery with target-owned REPL instances and expression-variable printing.

## Risks
The source-file basename is always `repl.c`, even for C++ or ObjC modes. Completeness and indentation are placeholders. Completion is unimplemented. Dummy-target creation from debugger-only input is rejected.

## Test/Build Signals
Tests should verify registration language set, target-required creation failure, target REPL storage, `PrintOneVariable` behavior for `$0`-style variables and normal values, and stable handling of dump errors.

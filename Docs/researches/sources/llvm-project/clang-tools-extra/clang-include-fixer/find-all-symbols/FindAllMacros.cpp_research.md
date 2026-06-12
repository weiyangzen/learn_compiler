# Research: sources/llvm-project/clang-tools-extra/clang-include-fixer/find-all-symbols/FindAllMacros.cpp

## Purpose
Implements preprocessor callbacks that collect macro definitions and macro uses for the symbol database.

## Important APIs/Data Structures
Key methods are `CreateMacroSymbol`, `MacroDefined`, `MacroExpands`, `Ifdef`, `Ifndef`, `MacroUsed`, and `EndOfMainFile`. It records counts in `SymbolInfo::SignalMap`.

## Control Flow
Macro definitions create a `Macro` `SymbolInfo` from the definition location and increment `Seen`. Macro expansions and conditional checks in the main file call `MacroUsed` and increment `Used`. At end of main file, collected symbols are reported and the map is cleared.

## Dependencies
Depends on `FindAllMacros.h`, `HeaderMapCollector`, `PathConfig`, `SymbolInfo`, Clang source manager/token/macro APIs, and LLVM path utilities.

## Integration Points
`FindAllSymbolsAction.cpp` registers this callback with the preprocessor. Results are sent to the shared `SymbolReporter` alongside AST-collected symbols.

## Risks
Macro contexts are intentionally ignored because preprocessing lacks namespace context. Macro uses outside the main file are skipped. Symbols with empty include paths are dropped, so path remapping/config quality affects macro availability.

## Test/Build Signals
Tests should cover macro definitions, expansions, `#ifdef`, `#ifndef`, main-file filtering, mapped headers, and end-of-file reporting. Build requires Clang Lex preprocessor callback APIs.

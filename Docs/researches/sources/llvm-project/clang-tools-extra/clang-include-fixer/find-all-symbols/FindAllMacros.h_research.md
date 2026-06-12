# Research: sources/llvm-project/clang-tools-extra/clang-include-fixer/find-all-symbols/FindAllMacros.h

## Purpose
Declares a `PPCallbacks` implementation that gathers macro symbols for find-all-symbols.

## Important APIs/Data Structures
`FindAllMacros` overrides `MacroDefined`, `MacroExpands`, `Ifdef`, `Ifndef`, and `EndOfMainFile`. It stores a `SignalMap`, non-owning `SymbolReporter`, `SourceManager`, and optional `HeaderMapCollector`.

## Control Flow
The preprocessor invokes callbacks as macros are defined or used. The collector converts these events into symbol signals and flushes them through the reporter at file end.

## Dependencies
Depends on `SymbolInfo.h`, `SymbolReporter.h`, Clang `PPCallbacks`, and optional support. Forward-declares `MacroInfo` and `HeaderMapCollector`.

## Integration Points
Constructed by `FindAllSymbolsAction` and registered on the compiler preprocessor. Its output feeds include-fixer symbol indexes.

## Risks
The reporter/source manager pointers must outlive the callback. Context-free macro symbols can collide across headers and namespaces are not represented.

## Test/Build Signals
Compile signal is compatibility with Clang preprocessor callback signatures. Tests should validate callback-to-report behavior with a fake reporter.

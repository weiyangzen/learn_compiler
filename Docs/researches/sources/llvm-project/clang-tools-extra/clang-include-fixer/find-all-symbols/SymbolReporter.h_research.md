# Research: sources/llvm-project/clang-tools-extra/clang-include-fixer/find-all-symbols/SymbolReporter.h

## Purpose
`SymbolReporter.h` defines the reporting interface used by find-all-symbols actions to hand collected symbols to an output sink.

## Important APIs and Data Structures
`SymbolReporter` is an abstract class with a virtual destructor and pure virtual `reportSymbols(StringRef FileName, const SymbolInfo::SignalMap &Symbols)`.

## Control Flow
The interface has no implementation flow. Producers call `reportSymbols` after processing a translation unit, and concrete reporters decide how to persist or aggregate the map.

## Dependencies
It depends on `SymbolInfo.h` and LLVM `StringRef` through included declarations.

## Integration Points
`FindAllSymbolsMain.cpp` implements `YamlReporter`, which writes each translation unit's map to a unique YAML file. Tests or alternate tools can provide in-memory reporters.

## Risks
The interface is synchronous and exposes a const reference only for the callback duration. Reporters doing asynchronous work must copy data. The filename interpretation is reporter-defined.

## Test/Build Signals
Build coverage comes through `FindAllSymbolsActionFactory` clients. Unit tests can use a fake reporter to assert exactly which symbols are emitted for a source file.

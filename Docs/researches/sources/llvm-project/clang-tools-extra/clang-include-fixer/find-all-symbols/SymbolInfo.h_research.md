# Research: sources/llvm-project/clang-tools-extra/clang-include-fixer/find-all-symbols/SymbolInfo.h

## Purpose
The header defines the symbol record format shared by symbol discovery, YAML storage, and include-fixer lookup.

## Important APIs and Data Structures
`SymbolInfo` stores `Name`, `SymbolKind`, `FilePath`, and a vector of context pairs. `ContextType` distinguishes namespace, record, and enum contexts. `Signals` stores `Seen` and `Used`; `SignalMap` is `std::map<SymbolInfo, Signals>`. `SymbolAndSignals` packages one symbol with its signals.

## Control Flow
The API exposes accessors, `SetFilePath`, comparison operators, and `getQualifiedName`. Free functions write and read YAML streams/documents.

## Dependencies
It uses LLVM `StringRef`, YAML traits, raw streams, and STL map/set/string/vector facilities.

## Integration Points
Symbol collectors create these records, reporters persist them, merge mode accumulates signal maps, and `YamlSymbolIndex` consumes their YAML representation for include suggestions.

## Risks
`SymbolInfo` ordering defines deduplication identity in maps. Contexts are stored inner-to-outer, so callers must maintain that invariant. Overloads in the same header intentionally collapse.

## Test/Build Signals
Useful tests should cover context ordering, anonymous namespace handling, enum constants, duplicate overload collapse, and YAML compatibility.

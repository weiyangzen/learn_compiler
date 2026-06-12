# Research: sources/llvm-project/clang-tools-extra/clang-include-fixer/find-all-symbols/SymbolInfo.cpp

## Purpose
`SymbolInfo.cpp` implements symbol identity, ranking signal arithmetic, qualified-name reconstruction, and YAML serialization for find-all-symbols output.

## Important APIs and Data Structures
It defines LLVM YAML traits for `SymbolAndSignals`, `SymbolInfo::Context`, `ContextType`, and `SymbolKind`. It implements `SymbolInfo`, `SymbolInfo::Signals`, `SymbolAndSignals`, `WriteSymbolInfosToStream`, and `ReadSymbolInfosFromYAML`.

## Control Flow
Serialization maps each YAML document to name, contexts, file path, type, seen, and used fields. Equality and ordering use `std::tie`. `getQualifiedName` prepends contexts from inner to outer while skipping enum-declaration contexts. Signal addition accumulates `Seen` and `Used`.

## Dependencies
It depends on LLVM YAML I/O, raw streams, command-line/file-system headers, and `SymbolInfo.h`.

## Integration Points
`find-all-symbols` emits YAML via `WriteSymbolInfosToStream`; merge mode and include-fixer YAML indexes read the same schema via `ReadSymbolInfosFromYAML`.

## Risks
The YAML schema is a cross-tool contract. Reordering contexts, changing enum names, or altering signal semantics can break existing databases. Read errors are not surfaced explicitly by `ReadSymbolInfosFromYAML`.

## Test/Build Signals
Tests should round-trip symbols with contexts, macros, unknown kinds, and accumulated signals. Merge tests should verify stable map ordering and equality semantics.

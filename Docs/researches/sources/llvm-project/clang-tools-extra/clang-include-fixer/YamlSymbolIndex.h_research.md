# Research: sources/llvm-project/clang-tools-extra/clang-include-fixer/YamlSymbolIndex.h

## Purpose
Declares the YAML-file implementation of `SymbolIndex` for include-fixer symbol databases.

## Important APIs/Data Structures
`YamlSymbolIndex` exposes `createFromFile`, `createFromDirectory`, and `search`. It privately owns a vector of `find_all_symbols::SymbolAndSignals`.

## Control Flow
Clients create an index from an explicit YAML path or by searching parent directories for a database filename, then query exact identifiers.

## Dependencies
Depends on `SymbolIndex.h`, `find-all-symbols/SymbolInfo.h`, LLVM `ErrorOr`, STL map/vector. The map include is unused in the header.

## Integration Points
Used as a concrete index in `SymbolIndexManager`. It consumes YAML databases produced by find-all-symbols tooling.

## Risks
It exposes `ErrorOr` rather than `Expected`, unlike `FuzzySymbolIndex::createFromYAML`, so callers must handle two LLVM error styles across index implementations. It performs exact lookup only.

## Test/Build Signals
Header compile signal is conformance to `SymbolIndex`. Tests should cover factory error handling and exact-match search after loading known YAML data.

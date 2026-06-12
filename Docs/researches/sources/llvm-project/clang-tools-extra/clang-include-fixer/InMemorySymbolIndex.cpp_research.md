# Research: sources/llvm-project/clang-tools-extra/clang-include-fixer/InMemorySymbolIndex.cpp

## Purpose
Implements an exact, fixed-content symbol index backed by an in-memory lookup table keyed by unqualified symbol name.

## Important APIs/Data Structures
Defines `InMemorySymbolIndex` constructor and `search`. The lookup table maps `std::string` names to vectors of `SymbolAndSignals`.

## Control Flow
Construction iterates the provided symbols and groups them by `Symbol.Symbol.getName()`. `search` performs a map lookup for the requested identifier and returns the stored vector or an empty vector.

## Dependencies
Depends on `InMemorySymbolIndex.h` and `find_all_symbols::SymbolAndSignals`.

## Integration Points
Useful for tests or callers that already have symbol data in memory. It implements `SymbolIndex`, so `SymbolIndexManager` can query it alongside YAML or fuzzy indexes.

## Risks
It only matches exact unqualified names and does no context filtering itself; filtering/ranking is left to `SymbolIndexManager`. It copies vectors on search return, which is simple but can be costly for large result lists.

## Test/Build Signals
Tests should verify grouping of duplicate names, empty results, and transparent lookup from `StringRef`. Build signal is successful inclusion in `clangIncludeFixer`.

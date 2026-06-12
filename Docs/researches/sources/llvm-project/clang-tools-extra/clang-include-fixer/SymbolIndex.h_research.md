# Research: sources/llvm-project/clang-tools-extra/clang-include-fixer/SymbolIndex.h

## Purpose
Defines the abstract interface for include-fixer symbol databases that map an unqualified identifier to symbol/header candidates.

## Important APIs/Data Structures
`SymbolIndex` has a virtual destructor and pure virtual `search(StringRef Identifier)` returning `std::vector<find_all_symbols::SymbolAndSignals>`.

## Control Flow
Concrete indexes implement lookup. `SymbolIndexManager` owns/queries them and applies context filtering/ranking across all results.

## Dependencies
Depends on `find-all-symbols/SymbolInfo.h`, LLVM `StringRef`, and STL vectors.

## Integration Points
Implemented by `InMemorySymbolIndex`, `YamlSymbolIndex`, and `FuzzySymbolIndex`. It is the database abstraction used by include-fixer sema code.

## Risks
The interface only exposes unqualified identifier lookup, so context-aware matching must be layered above it. Returned vectors copy symbol data and may include popularity signals that later stages strip.

## Test/Build Signals
Any implementation must compile against this abstract contract. Tests for manager behavior can use a mock implementation of this interface.

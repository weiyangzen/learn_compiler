# Research: sources/llvm-project/clang-tools-extra/clang-include-fixer/InMemorySymbolIndex.h

## Purpose
Declares a simple exact-match `SymbolIndex` implementation for a fixed vector of symbols.

## Important APIs/Data Structures
`InMemorySymbolIndex` exposes a constructor taking `std::vector<SymbolAndSignals>` and overrides `search`. Its private `LookupTable` is a heterogeneous-comparable `std::map`.

## Control Flow
Callers provide all symbols upfront. Subsequent searches return candidates grouped by unqualified identifier.

## Dependencies
Depends on `SymbolIndex.h`, STL map/string/vector, and find-all-symbols data types through the base interface.

## Integration Points
Useful in include-fixer tests, small embedded indexes, and as one of several indexes managed by `SymbolIndexManager`.

## Risks
No synchronization is provided, though read-only searches after construction are naturally safe if the object is not mutated. It cannot load data itself and has no fuzzy behavior.

## Test/Build Signals
Header compile signal is conformance to `SymbolIndex`. Tests should ensure constructor grouping and search behavior match exact-match expectations.

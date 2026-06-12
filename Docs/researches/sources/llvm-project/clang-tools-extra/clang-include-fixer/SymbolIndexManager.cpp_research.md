# Research: sources/llvm-project/clang-tools-extra/clang-include-fixer/SymbolIndexManager.cpp

## Purpose
Implements multi-index lookup, context matching for qualified names, nested-name fallback, and candidate ranking for include-fixer.

## Important APIs/Data Structures
Key functions are `similarityScore`, `rank`, and `SymbolIndexManager::search`. It works with `SymbolInfo`, `SymbolAndSignals`, path segment iterators, and symbol context vectors.

## Control Flow
`search` splits the query on `::`, detects leading global scope, queries every index for the current last name, filters candidates by context from innermost outward, optionally strips trailing name parts for nested-search fallback, ranks matches, strips signal data, and returns `SymbolInfo`s.

## Dependencies
Depends on `SymbolIndexManager.h`, `find-all-symbols/SymbolInfo.h`, LLVM STL extras, small vectors, string maps, path utilities, debug logging, and `<cmath>` for popularity weighting.

## Integration Points
Called by `IncludeFixerSemaSource::query`. It combines results from exact/fuzzy/YAML/in-memory indexes and chooses the order used by include insertion.

## Risks
Ranking favors header path similarity and `log2(Seen)` popularity, so bad signal data can dominate. Context matching is suffix-based and explicitly lacks full-match support except for fully qualified queries. Nested fallback intentionally ignores functions/variables/macros after taking a prefix.

## Test/Build Signals
Tests should cover fully qualified names, namespace scopes, enum context skipping, nested class fallback, multiple index aggregation, no-thread deferred construction, ranking by file similarity/popularity, and tie-breaking by header path.

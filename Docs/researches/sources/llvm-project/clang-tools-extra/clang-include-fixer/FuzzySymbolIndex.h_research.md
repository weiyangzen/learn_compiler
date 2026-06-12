# Research: sources/llvm-project/clang-tools-extra/clang-include-fixer/FuzzySymbolIndex.h

## Purpose
Declares the fuzzy lookup variant of `SymbolIndex`, refining exact symbol lookup into tokenized prefix matching suitable for autocomplete-style queries.

## Important APIs/Data Structures
The class inherits `SymbolIndex` and declares `createFromYAML`, `tokenize`, and `queryRegexp`. It returns `find_all_symbols::SymbolAndSignals` candidates from the inherited `search` contract.

## Control Flow
Clients create an implementation from a YAML symbol file or use the static helpers to implement other fuzzy indexes. Searches are expected to match token prefixes rather than exact identifiers.

## Dependencies
Depends on `SymbolIndex.h`, `find-all-symbols/SymbolInfo.h`, LLVM strings/errors, and standard strings/vectors.

## Integration Points
Usable anywhere a `SymbolIndex` is accepted, especially by `SymbolIndexManager`. It consumes YAML data produced by find-all-symbols tooling.

## Risks
The header comments describe optional implementation behavior such as truncation or refusing short queries, but the in-memory implementation does neither. Callers should not assume exact-match semantics from this index type.

## Test/Build Signals
Compile tests verify it satisfies the `SymbolIndex` interface. Behavioral tests should validate tokenization examples from the comments and `createFromYAML` error propagation.

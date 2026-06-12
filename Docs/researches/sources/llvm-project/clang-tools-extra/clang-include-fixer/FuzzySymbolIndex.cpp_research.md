# Research: sources/llvm-project/clang-tools-extra/clang-include-fixer/FuzzySymbolIndex.cpp

## Purpose
Implements a fuzzy symbol index that loads YAML symbol data, tokenizes symbol names and queries, and returns candidates matching prefix-like token patterns.

## Important APIs/Data Structures
Key APIs are `FuzzySymbolIndex::tokenize`, `queryRegexp`, and `createFromYAML`. The local `MemSymbolIndex` stores pairs of tokenized symbol text and `SymbolAndSignals`.

## Control Flow
`createFromYAML` reads a YAML file and builds `MemSymbolIndex`. During construction, each symbol name is tokenized and joined with spaces. `search` tokenizes the query, builds a regex anchored at the start, scans all stored symbols, and returns matching candidates.

## Dependencies
Depends on `FuzzySymbolIndex.h`, LLVM `Regex`, memory buffers through `createFromYAML`, and `find_all_symbols::ReadSymbolInfosFromYAML`.

## Integration Points
Can be installed into `SymbolIndexManager` as a `SymbolIndex`. It is useful for autocomplete-like matching rather than exact include-fixer lookups.

## Risks
Search is linear over all symbols and can be expensive for large databases. The regex is constructed from token text without escaping, but tokens are restricted to alphanumeric lowercase/digit sequences by `tokenize`. Very short queries can produce broad result sets because there is no truncation or minimum length.

## Test/Build Signals
Tests should cover camel case, acronym, snake case, numeric, punctuation, multi-token query behavior, and YAML load failures. Build requires LLVM regex and symbol YAML parser support.

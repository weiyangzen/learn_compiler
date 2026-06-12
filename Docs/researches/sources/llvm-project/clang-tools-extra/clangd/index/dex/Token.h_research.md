# Research: sources/llvm-project/clang-tools-extra/clangd/index/dex/Token.h

## Purpose
This header defines Dex search tokens, the keys used by the inverted index to map symbol attributes to posting lists.

## Important APIs/Data Structures
`Token` contains a `Kind` plus string `Data`. Kinds are `Trigram`, `Scope`, `ProximityURI`, `Type`, and `Sentinel`. Equality compares both fields, `operator<<` renders compact diagnostic prefixes, and `hash_value` combines kind and data. A `DenseMapInfo<Token>` specialization supplies empty and tombstone sentinels so tokens can key LLVM dense maps and sets.

## Control Flow
Index construction emits tokens for each symbol's name trigrams, scope, declaration URI parents, type, and internal sentinels. Query construction creates tokens from request fields and looks them up in `Dex::InvertedIndex`.

## Dependencies
The file uses LLVM hashing and raw streams plus standard strings/vectors. It is intentionally independent of `Symbol` definitions.

## Integration Points
`Dex.cpp` uses `Token` as `DenseMap<Token, PostingList>` keys. `Trigram.cpp` returns query `Token`s for fuzzy matching. `PostingList` iterators can keep a token pointer for readable dumps.

## Risks
The token stores raw strings; the comment notes this is costly for long URI prefixes and repeated token data. Sentinel keys are ordinary tokens with fixed strings, so no real token should rely on `Kind::Sentinel` for user-visible matching. Misspelled comment text has no behavior impact but confirms this is a compact internal primitive rather than a polished API.

## Test/Build Signals
Tests should cover hashing/equality by kind and data, stream rendering, dense-map behavior, and lookup separation between identical data in different token kinds.

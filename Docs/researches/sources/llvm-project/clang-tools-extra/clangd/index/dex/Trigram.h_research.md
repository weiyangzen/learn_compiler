# Research: sources/llvm-project/clang-tools-extra/clangd/index/dex/Trigram.h

## Purpose
This header declares the compact trigram representation and trigram-generation APIs used by Dex fuzzy search.

## Important APIs/Data Structures
`Trigram` stores up to three characters plus a length byte in a four-byte array. It supports one-, two-, and three-character constructors, `str()`, equality, ordering, and LLVM dense-map sentinels. `generateIdentifierTrigrams` emits unique symbol-name trigrams into a caller-provided vector. `generateQueryTrigrams` returns query trigram `Token`s.

## Control Flow
Indexing calls the identifier generator and then later converts each compact `Trigram` to a `Token` string when building the final inverted index. Query handling directly returns `Token`s because it is not on the same hot indexing path.

## Dependencies
The header depends on `Token.h`, LLVM bit casting, standard arrays, and strings. Its `DenseMapInfo<Trigram>` implements a MurmurHash3 finalization step over the compact integer representation.

## Integration Points
`Dex.cpp` stores `Trigram` keys in an intermediate build map before materializing `Token::Kind::Trigram` posting lists. `Trigram.cpp` provides the generation logic, and `FuzzyMatch` supplies text segmentation semantics.

## Risks
The representation steals length byte values 4 and 5 as sentinels, so valid trigrams are limited to lengths 0 through 3. `id()` uses `llvm::bit_cast<uint32_t>` over the array, making the exact byte layout central to hashing and ordering. Any fuzzy segmentation change can alter index compatibility and search recall.

## Test/Build Signals
Useful tests include dense-map sentinel behavior, one/two/three-character string conversion, ordering stability, and end-to-end query generation consistency with identifier generation.

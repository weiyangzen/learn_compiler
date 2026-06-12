# Research: sources/llvm-project/clang-tools-extra/clangd/index/dex/Dex.h

## Purpose
This header declares the Dex `SymbolIndex` implementation and its in-memory storage model. It is the public integration point for code that wants an efficient clangd static index backed by tokens, compressed posting lists, and query iterators.

## Important APIs/Data Structures
`Dex` subclasses `SymbolIndex` and overrides `fuzzyFind`, `lookup`, `refs`, `containedRefs`, `relations`, `reverseRelations`, `indexedFiles`, and `estimateMemoryUsage`. Templated constructors accept ranges of symbols, refs, relations, optional indexed files, content flags, and backing payload ownership. `RevRef` is an internal wrapper that stores a `Ref` pointer plus its target symbol for `containedRefs`. Core fields include sorted `Symbols`, `SymbolQuality`, `LookupTable`, `InvertedIndex`, `Corpus`, `Refs`, `RevRefs`, `Relations`, `ReverseRelations`, `KeepAlive`, `Files`, `IdxContents`, and `BackingDataSize`.

## Control Flow
Constructors copy or retain references to input records, populate relation maps, and call `buildIndex`. Static `build` adapts slab ownership into a `SymbolIndex`. Query methods declared here are implemented in `Dex.cpp` and route requests through lookup maps, iterator trees, or reverse-reference search.

## Dependencies
The header depends on `Index.h`, `Relation.h`, `Iterator.h`, `PostingList.h`, `Token.h`, and LLVM `StringSet`. It exposes `generateProximityURIs` for tests.

## Integration Points
Consumers interact with `Dex` through `SymbolIndex`, usually via `loadIndex` or `Dex::build`. Remote index serving, `dexp`, and index serialization loaders all depend on this interface rather than on iterator internals.

## Risks
The primary constructor assumes the input symbol/ref storage outlives the index unless a backing payload constructor is used. `KeepAlive` is a type-erased ownership workaround and must retain all referenced slab data. `RelationKind` is stored as `uint8_t`, guarded by a static assert; enum-size changes would break map keys.

## Test/Build Signals
Compile coverage comes from clangd index libraries. Unit tests should exercise all constructor forms, ownership/lifetime scenarios, `indexedFiles` behavior when files are or are not supplied, and `generateProximityURIs`.

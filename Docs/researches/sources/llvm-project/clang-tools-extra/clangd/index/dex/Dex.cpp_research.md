# Research: sources/llvm-project/clang-tools-extra/clangd/index/dex/Dex.cpp

## Purpose
This file implements the Dex in-memory `SymbolIndex`: a low-latency inverted index for clangd symbol search, lookup, references, contained references, relations, reverse relations, indexed-file queries, and memory accounting.

## Important APIs/Data Structures
`Dex::build` owns slabs and constructs `Dex`. `Dex::buildIndex` creates `LookupTable`, quality-sorted `Symbols`, `SymbolQuality`, token-to-`PostingList` `InvertedIndex`, and optionally reverse reference records. `IndexBuilder` is the main build helper, collecting trigram, scope, type, proximity URI, and code-completion restriction posting lists before compressing them. The special `RestrictedForCodeCompletion` sentinel token narrows completion searches.

## Control Flow
Construction stores external data pointers, relation maps, and optional backing data, then calls `buildIndex`. `fuzzyFind` builds a query tree from trigram intersection, scope union, file proximity boosts, preferred-type boosts, and optional completion restriction. It consumes candidate doc IDs, post-filters names with `FuzzyMatcher`, combines fuzzy score, symbol quality, and iterator boost, then returns top results. `lookup`, `refs`, `containedRefs`, `relations`, and `reverseRelations` are direct table scans with optional limits. `generateProximityURIs` emits a bounded URI-parent chain for indexing and query boosting.

## Dependencies
Dex relies on `Iterator`, `PostingList`, `Token`, `Trigram`, `FuzzyMatch`, `Quality`, `FileDistance`, `URI`, `Index`, `Relation`, LLVM containers, tracing, and logging.

## Integration Points
`loadIndex(..., UseDex=true)` and `Dex::build` expose this implementation through `SymbolIndex`. The remote server loads Dex for serving RPCs, `dexp` uses it for local exploration, and completion uses fuzzy find plus relevance signals.

## Risks
The corpus doc ID order is quality-sorted, so all posting-list and scoring code assumes stable sorted indices. The `relations` and `reverseRelations` limit handling is global across subjects and does not return a has-more boolean, so callers cannot distinguish truncation. `reverseRelations` asserts only `OverriddenBy` is supported. Proximity URI generation is heuristic and capped at five entries, which can underrepresent deep trees.

## Test/Build Signals
Important signals include Dex build/search tests, iterator query-tree tests, proximity URI unit tests, completion-quality tests, relation/ref lookup tests, and index load tests that build Dex with and without contained-ref support.

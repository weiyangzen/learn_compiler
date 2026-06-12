# Research: sources/llvm-project/clang-tools-extra/clangd/unittests/DexTests.cpp

## Purpose
This file tests clangd's Dex index backend and its query iterators, tokenization, fuzzy search, lookup, references, relations, indexed-file reporting, and ranking boosts. Dex is the in-memory symbol index used by clangd for fast symbol retrieval.

## Important APIs/Data Structures
- `PostingList`, `Iterator`, and `Corpus`: low-level posting-list iterators plus `intersect()`, `unionOf()`, `limit()`, `boost()`, `all()`, and `none()`.
- `DocID` and iterator scores: consumed by local `consumeIDs()`.
- `Token`, `Trigram`, `generateIdentifierTrigrams()`, and `generateQueryTrigrams()`: build index/search tokens for fuzzy matching.
- `Dex` and `Dex::build()`: construct the index from symbols, refs, relations, indexed files, and content flags.
- `FuzzyFindRequest`, `RefsRequest`, and `RelationsRequest`: query objects for symbol, reference, and relation retrieval.
- `Symbol`, `SymbolID`, `Ref`, `Relation`, `RefSlab`, `RelationSlab`, and `SymbolSlab`: index payloads from clangd's index layer.
- Test helpers from `TestIndex.h`: `generateSymbols()`, `generateNumSymbols()`, `symbol()`, `match()`, and `lookup()`.

## Control Flow
The first block exercises iterator semantics: document iteration, AND/OR over two or three lists, empty intersections, complex query trees with accumulated boosts, string representations, limiting, true/all iterators, boost scoring, and iterator optimizer flattening/short-circuit behavior. The token tests validate generated trigrams for identifiers and queries across case boundaries, underscores, short strings, and compound names, plus proximity URI generation. The Dex index tests build small symbol slabs and run lookup, fuzzy find, limited results with incomplete flags, short-query behavior, scoped and wildcard searches, case-insensitive matching, unknown scopes, code-completion restriction, proximity-path ranking, preferred-type ranking, refs, relations, indexed-file presence, and template-specialization display names.

## Dependencies
The file includes clangd test helpers (`TestFS.h`, `TestIndex.h`), core index headers, Dex-specific headers, LLVM `ScopedPrinter`, GTest/GMock, and standard containers. It uses only synthetic symbols and in-memory slabs, avoiding AST parsing.

## Integration Points
Dex implements clangd's `SymbolIndex` operations used by workspace symbols, code completion, go-to-reference, type hierarchy relations, and file coverage checks. These tests specify how query tokens and posting-list expressions map to user-visible fuzzy search and how ranking inputs such as proximity paths and preferred types affect limited results.

## Risks
Iterator optimizations must preserve boost scores; some simplifications are intentionally avoided because they would drop boosts. Short queries use special semantics and can mark results incomplete. Scope matching must avoid accidentally accepting all symbols for unknown scopes. Ranking-sensitive tests with `Limit = 1` can fail if scoring constants change. Template specialization queries currently do not filter by argument list, as noted by the FIXME.

## Test/Build Signals
The `DexIterators.*`, `DexTrigrams.*`, `DexSearchTokens.*`, `Dex.*`, `DexTest.*`, `DexTests.*`, and `DexIndex.*` cases provide coverage from primitive iterator behavior through full `SymbolIndex` operations. Passing them is a strong signal that Dex query construction, token generation, and payload retrieval remain compatible with clangd callers.

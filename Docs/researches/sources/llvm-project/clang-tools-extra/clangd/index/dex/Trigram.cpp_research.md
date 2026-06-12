# Research: sources/llvm-project/clang-tools-extra/clangd/index/dex/Trigram.cpp

## Purpose
This file implements trigram generation for Dex fuzzy search. It converts symbol names and query strings into compact fuzzy-matching tokens that can cheaply prefilter candidate symbols.

## Important APIs/Data Structures
`identifierTrigrams` is the internal generator that walks fuzzy-match character roles and emits possible one-, two-, and three-character trigrams. `generateIdentifierTrigrams` deduplicates generated `Trigram` values, using linear lookup for shorter identifiers and sort/unique for longer identifiers. `generateQueryTrigrams` produces unique `Token::Kind::Trigram` query tokens from segmented query text.

## Control Flow
Symbol-side generation lowercases the identifier, computes `Head`/`Tail` roles with `calculateRoles`, builds jump targets to the next tail or next head, emits three-character fuzzy paths, then emits limited short trigrams for prefix-like short queries. Query-side generation lowercases the query, collects consecutive head/tail characters into length-three windows, and falls back to a short trigram when no full trigram exists.

## Dependencies
The file depends on `FuzzyMatch.h`, `Token.h`, `Trigram.h`, LLVM containers/string helpers, and standard character/string utilities.

## Integration Points
`Dex::IndexBuilder` calls `generateIdentifierTrigrams` for every symbol name. `Dex::fuzzyFind` calls `generateQueryTrigrams` and intersects the resulting posting lists before running the full `FuzzyMatcher`.

## Risks
The symbol-side and query-side algorithms must remain semantically aligned, especially for short queries and delimiter/head role handling. The code assumes `Identifier` is non-empty inside `identifierTrigrams`; the public wrapper guards that. The fallback short-query behavior can broaden candidate sets and relies on later fuzzy filtering for precision.

## Test/Build Signals
Tests should cover camelCase, separators, leading delimiters, empty identifiers/queries, short one- and two-character queries, duplicate trigram removal, and the threshold path for long identifiers.

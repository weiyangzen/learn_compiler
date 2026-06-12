# Research: sources/llvm-project/clang-tools-extra/clangd/Quality.cpp

## Purpose
`Quality.cpp` implements clangd's heuristic extraction and scoring logic for ranking symbols and completion candidates. It converts Sema and index results into normalized quality/relevance signals, applies multipliers and penalties, and produces sortable scores used by completion, symbol search, and indexes.

## Important APIs/Data Structures
The main implemented methods are `SymbolQualitySignals::merge()`, `SymbolQualitySignals::evaluateHeuristics()`, `SymbolRelevanceSignals::merge()`, `SymbolRelevanceSignals::computeASTSignals()`, `SymbolRelevanceSignals::calculateDerivedSignals()`, `SymbolRelevanceSignals::evaluateHeuristics()`, `evaluateSymbolAndRelevance()`, `sortText()`, and debug stream operators.

Internal helpers categorize declarations and index symbols, detect declarations/usings in the main file, recognize instance members, compute accessible scope, compute file/scope proximity scores, and detect context-word matches. `SignatureQualitySignals` only gets debug printing here; its ranking use is elsewhere.

## Control Flow
Signal extraction begins by merging one or more data sources. Sema completion results contribute availability, declaration category, implementation-detail status, reserved names, access/availability failures, Sema file proximity, instance-member state, base-class membership, scope, fix-it requirements, and optional main-file AST reference signals. Index symbols contribute deprecation, implementation detail, reference counts, category, URI, scope, visibility, instance-member state, and main-file reference/namespace signals.

Quality scoring starts at `1`, boosts high reference counts with a smooth sigmoid-like function, penalizes deprecated/reserved/implementation-detail symbols, and adjusts by symbol category. Relevance scoring returns `0` for forbidden results, multiplies by name match, file proximity, scope proximity, context-word match, accessible scope, preferred-type match, member-access appropriateness, base-class penalty, fix-it penalty, and main-file reference boosts.

`sortText()` encodes `-Score` as an order-preserving hex representation of IEEE float bits and appends a tiebreak string, giving LSP clients a lexicographic key that sorts highest scores first.

## Dependencies
The file depends on `Quality.h`, clangd AST helpers, `ASTSignals`, `FileDistance`, `SourceCode`, `index/Symbol.h`, Clang AST declaration/type APIs, Clang Sema completion APIs, and LLVM casting, math, format, and raw stream utilities.

## Integration Points
`CodeComplete.cpp` uses these signals to rank candidates and produce `CompletionItem::score`/`sortText`. `FindSymbols.cpp`, `XRefs.cpp`, and index implementations use the same quality/relevance concepts to rank workspace symbols and search results. `DecisionForest.cpp` consumes the declared signal structures as model features, while `Quality.cpp` remains the heuristic fallback.

## Risks
Ranking behavior is sensitive to multiplier changes; small-looking adjustments can reorder large result sets. Sema and index signals are not identical, so merging order and default values matter. Scope computation depends on Clang linkage and declaration-context details, with special cases for injected class names and constructors. Main-file signal boosts require stable symbol IDs and namespace scopes, and deliberately skip unstable linkage.

`sortText()` relies on IEEE-754 float layout and on the client sorting strings lexicographically. File and scope proximity scoring assume `FileDistanceOptions` defaults, so changing distance costs may alter ranking semantics.

## Test/Build Signals
`QualityTests.cpp` covers signal extraction, heuristic sanity, scope proximity, sort-text ordering, constructor/destructor/operator categorization, instance-member detection, and fix-it penalties. Completion tests also serve as integration signals for ranking. Build failures often indicate Clang AST/Sema API changes, index symbol enum drift, or feature-model changes that no longer match `Quality.h`.

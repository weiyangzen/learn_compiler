# Research: sources/llvm-project/clang-tools-extra/clangd/Quality.h

## Purpose
`Quality.h` declares clangd's reusable ranking vocabulary for ambiguous results such as completions and symbol searches. It separates signal collection from score evaluation so Sema, index, AST, and context-derived data can be combined, debugged, and fed either heuristic or model-based rankers.

## Important APIs/Data Structures
`SymbolQualitySignals` describes source-independent symbol desirability: deprecation, reserved names, implementation-detail status, reference count, and broad symbol category. `SymbolRelevanceSignals` describes query-specific relevance: name match, context words, forbidden/fix-it state, base-class state, file proximity, scope proximity, Sema scope evidence, accessible scope, completion context, instance membership, preferred-type matching, filter length, and main-file reference signals.

`DerivedSignals` computes secondary values such as name/context-word match, file-proximity distance, and scope-proximity distance. `DecisionForestScores` models machine-learned ranking output. `TopN<T>` is a lossy bounded heap retaining the best `N` items under a comparator. `sortText()` converts a score and tiebreak string into an LSP-compatible sort key. `SignatureQualitySignals` summarizes overload ranking data.

## Control Flow
Callers create default signal structs, explicitly set query fields such as `Name`, `NameMatch`, proximity matchers, context, and query type, then merge Sema and/or index sources. They can call heuristic evaluators directly, combine quality and relevance with `evaluateSymbolAndRelevance()`, or pass the signals to `evaluateDecisionForest()`.

For result limiting, callers push candidates into `TopN`; once full, it drops candidates that do not beat the current worst retained item and returns sorted items from best to worst.

## Dependencies
The header depends on `FileDistance.h`, Clang `CodeCompleteConsumer`, LLVM string/string-set utilities, and standard optional/vector/function/comparator support. It forward-declares `ASTSignals`, `Symbol`, `URIDistance`, `CodeCompletionResult`, and `llvm::raw_ostream`.

## Integration Points
Completion ranking, workspace symbol ranking, index query pruning, and decision-forest scoring all share these structures. `CodeComplete.h` exposes `RecordCCResult` and decision-forest hooks using these types. Index implementations use `TopN` and symbol quality scores to avoid materializing or returning weak candidates.

## Risks
The signal structs are intentionally mutable aggregates, so callers must initialize required query-specific fields such as `Name` and `NameMatch` correctly. Defaults are neutral in some contexts but meaningful in others, especially `Scope`, `Query`, `Context`, and proximity match pointers. `TopN` comparator semantics are easy to misuse because it stores a heap while exposing best-to-worst output.

Model-based ranking depends on field stability: renaming, removing, or reinterpreting signals can silently invalidate decision-forest features. Score and sort-key consumers must remember that quality and relevance can be evaluated independently or combined depending on the ranking model.

## Test/Build Signals
Unit tests should cover signal defaults, merges from Sema and index sources, derived signals, `TopN` retention order, heuristic score monotonicity, decision-forest adapter compatibility, and `sortText()` ordering. Build failures usually point to Clang completion API changes, index symbol model changes, or feature-model generated code expecting a changed signal field.

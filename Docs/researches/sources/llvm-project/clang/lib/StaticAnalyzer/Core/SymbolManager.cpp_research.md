# Research: sources/llvm-project/clang/lib/StaticAnalyzer/Core/SymbolManager.cpp

Source group: `group-005006-8ec6955c74f9`
Grouped report: `Docs/researches/groups/group-005006-8ec6955c74f9_research.md`

## `sources/llvm-project/clang/lib/StaticAnalyzer/Core/SymbolManager.cpp`
Purpose: defines symbol dumping/iteration utilities plus symbol liveness and dependency tracking used during state cleanup. Important symbols: `SymExpr::symbol_iterator`, `SymbolConjured::getStmt`, type accessors for `Symbol*` subclasses, `SymbolManager::canSymbolicate`, dependency APIs, and `SymbolReaper::{markLive,isLive,isLiveRegion,isReadableRegion}`. Dependencies/integration: depends on CFG element kinds, `MemRegion` hierarchy, `RelaxedLiveVariables`, `StoreManager::includedInBindings`, and analyzer symbol classes; this is the bridge between symbolic expressions and path-sensitive garbage collection. Risks/study notes: liveness is intentionally approximate for some regions (`AllocaRegion`, `MemSpaceRegion`, etc.), metadata symbols require special `markInUse`, and `SymSymExpr` currently requires both operands live; comments flag over-approximation and store-query caching as key behavior to understand when debugging leaks or stale symbols.

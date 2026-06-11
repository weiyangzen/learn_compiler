# Research: sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/RetainCountChecker/RetainCountChecker.cpp

Source group: `group-004995-03164a6d1085`
Grouped report: `Docs/researches/groups/group-004995-03164a6d1085_research.md`

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/RetainCountChecker/RetainCountChecker.cpp`
- Purpose: core path-sensitive retain/release checker for Cocoa, CoreFoundation, and OSObject conventions, including leaks, over-release, use-after-release, incorrect returns, bridging, and out-parameter ownership.
- Important state: `RefBindings` maps `SymbolRef -> RefVal`; `RefVal` stores ownership kind, retain/autorelease counts, type, and ivar-access history.
- Key symbols: `getRefBinding()/setRefBinding()`, `checkPostCall()`, `checkSummary()`, `updateSymbol()`, `processReturn()`, `handleAutoreleaseCounts()`, `handleSymbolDeath()`, `processLeaks()`, `evalCall()`, `checkBeginFunction()/checkEndFunction()`.
- Integration role: driven by `RetainSummaryManager` summaries, plus special handling for ObjC literals, bridged casts, ivar loads, inlined calls, dead symbols, region invalidation, and known identity-style functions.
- Risks: many heuristics intentionally suppress or relax diagnostics, especially around direct ivar access, blocks, ARC, smart pointers, and escaping regions; correctness depends heavily on summary quality and `RefVal` state transitions.
- Study notes: this file is the state-machine engine, not the summary database. The most important reading path is `checkPostCall()` -> `checkSummary()` -> `updateSymbol()` plus return/leak handling on function exit.

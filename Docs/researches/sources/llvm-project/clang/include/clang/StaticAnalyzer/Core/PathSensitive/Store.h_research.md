# Research: sources/llvm-project/clang/include/clang/StaticAnalyzer/Core/PathSensitive/Store.h

Source group: `group-004816-ec8260c3fce2`
Grouped report: `Docs/researches/groups/group-004816-ec8260c3fce2_research.md`

## `sources/llvm-project/clang/include/clang/StaticAnalyzer/Core/PathSensitive/Store.h`
Purpose: declares the symbolic memory-store interface and `StoreManager` abstraction. Important symbols/configuration: `Store` as opaque pointer, `BindResult`, virtual APIs for binding/lookup/default bindings/invalidation/frame entry/reachability scans, and helpers for lvalue construction, array-to-pointer decay, region casting, and base/derived object casts. Dependencies: AST types, `MemRegion`, `SValBuilder`, `SVals`, `StoreRef`, `ProgramState_Fwd`, `SymExpr`, and call/symbol reaper machinery. Integration role: encapsulates the analyzer memory model behind immutable store snapshots; `ProgramState` uses it for all memory reads/writes, invalidation, and region-based symbolic operations. Risks: many APIs are subtle about default binding versus explicit subregion binding; invalidation has rich side effects and bookkeeping hooks; `Store` itself is untyped `const void *`, so correctness rests entirely on manager discipline. Study notes: the core conceptual split is “region hierarchy from `MemRegion` + value domain from `SVal` + store backend implementing bindings over that space”.

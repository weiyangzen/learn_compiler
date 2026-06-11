# Research: sources/llvm-project/clang/lib/StaticAnalyzer/Core/ProgramState.cpp

Source group: `group-005003-62a91300f088`
Grouped report: `Docs/researches/groups/group-005003-62a91300f088_research.md`

## `sources/llvm-project/clang/lib/StaticAnalyzer/Core/ProgramState.cpp`
- Purpose: implements persistent path-sensitive `ProgramState`, its manager, region/store invalidation plumbing, environment/store dead-binding cleanup, state uniquing, assumptions, binding helpers, and reachable-symbol scanning.
- Important symbols/config:
  - Lifetime/refcount hooks: `ProgramStateRetain`, `ProgramStateRelease`.
  - `ProgramStateManager` owns `StoreManager`, `ConstraintManager`, `SValBuilder`, `CallEventManager`.
  - Binding/invalidation APIs: `bindLoc`, `bindDefaultInitial`, `bindDefaultZero`, `invalidateRegions`, `killBinding`, `BindExpr`, `enterStackFrame`.
  - Value-shaping helpers: `desugarReference`, `wrapSymbolicRegion`, `getSVal`, `getLValue(FieldDecl/IndirectFieldDecl)`.
  - Constraint helpers: `assumeInBoundDual`, `assumeInBound`, `isNull`, `isNonNull`, `areEqual`.
  - Persistence/uniquing: `getInitialState`, `getPersistentState`, `makeWithStore`, `cloneAsPosteriorlyOverconstrained`, GDM add/remove/context lookup.
  - Reachability walker: `ScanReachableSymbols`.
- Dependencies:
  - CFG, `AnalysisManager`, `ExprEngine`, `CallEvent`, dynamic type support, store/constraint managers, JSON output helpers.
- Integration role:
  - This is the central immutable state object threading through the analyzer graph.
  - It mediates between store/environment/constraints and notifies `ExprEngine` about region changes, pointer escapes, and failed binds.
  - GDM support is the extension point used by checker and engine state traits.
- Risks:
  - Correctness depends on precise coordination between store mutation and checker notifications; missed escape/change callbacks would leave stale checker data.
  - `desugarReference` and `wrapSymbolicRegion` encode canonicalization assumptions that callers must respect.
  - State uniquing/recycling is manual and performance-sensitive; refcount bugs would be catastrophic.
  - Invalidation is intentionally broad and can lose precision quickly, especially with pointer escape enabled.
- Study notes:
  - Read `invalidateRegions()` carefully: store invalidation happens first, then pointer-escape checker notification, then region-change processing.
  - `getPersistentState()` is the persistence core: profile, reuse from `FoldingSet`, or placement-new into recycled storage.
  - `ScanReachableSymbols` explains how symbol liveness reaches through regions, compound values, lazy values, and block captures.

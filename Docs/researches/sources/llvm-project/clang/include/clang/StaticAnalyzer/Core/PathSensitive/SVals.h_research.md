# Research: sources/llvm-project/clang/include/clang/StaticAnalyzer/Core/PathSensitive/SVals.h

Source group: `group-004816-ec8260c3fce2`
Grouped report: `Docs/researches/groups/group-004816-ec8260c3fce2_research.md`

## `sources/llvm-project/clang/include/clang/StaticAnalyzer/Core/PathSensitive/SVals.h`
Purpose: defines the analyzer’s abstract value classes and concrete loc/nonloc payload variants. Important symbols/configuration: base `SVal` API, kind/profile/equality/type-query helpers, `DefinedOrUnknownSVal` layering, `Loc`/`NonLoc`, and concrete variants like `nonloc::SymbolVal`, `nonloc::LazyCompoundVal`, `nonloc::PointerToMember`, `loc::MemRegionVal`, and concrete integers. Dependencies: AST types, `APSIntPtr`, `SymExpr`, LLVM folding/immutable containers, and `SValBuilder`-related forward declarations. Integration role: this is the universal value domain passed through environment, store, constraints, and transfer functions. Risks: many semantics are representational conventions rather than strong type guarantees, especially around pointer-as-loc, loc-as-integer, and lazy compound snapshots; the comments explicitly warn that `LazyCompoundVal`’s region is only a provenance handle, not materializable storage. Study notes: pay close attention to the loc/nonloc split and the helper APIs `getAsSymbol`, `getAsRegion`, `getType`, because much analyzer logic branches on them.

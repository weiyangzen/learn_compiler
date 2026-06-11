# Research: sources/llvm-project/clang/lib/StaticAnalyzer/Core/ExprEngineCallAndReturn.cpp

Source group: `group-005003-62a91300f088`
Grouped report: `Docs/researches/groups/group-005003-62a91300f088_research.md`

## `sources/llvm-project/clang/lib/StaticAnalyzer/Core/ExprEngineCallAndReturn.cpp`
- Purpose: implements `ExprEngine` call/return flow, including stack-frame entry/exit, return-value binding, dead-symbol cleanup, conservative call evaluation, and inlining policy decisions.
- Important symbols/config:
  - `processCallEnter`, `processCallExit`, `VisitCallExpr`, `VisitReturnStmt`, `defaultEvalCall`, `conservativeEvalCall`, `inlineCall`, `shouldInlineCall`.
  - `adjustReturnValue()` handles covariant return adjustments for devirtualized C++ calls by inserting derived-to-base casts through `StoreManager::evalDerivedToBase`.
  - Program-state traits: `DynamicDispatchBifurcationMap`, `CTUDispatchBifurcation`, array-construction/destruction traits cleaned by `removeStateTraitsUsedForArrayEvaluation()`.
  - Statistics: `NumOfDynamicDispatchPathSplits`, `NumInlinedCalls`, `NumReachedInlineCountMax`.
- Dependencies:
  - Core analyzer graph/state types: `ExplodedNode`, `ProgramStateRef`, `CallEvent`, `WorkList`, `CheckerManager`, `StoreManager`.
  - AST/CFG/C++ semantics: `CFG`, `ReturnStmt`, `CXXConstructExpr`, `CXXNewExpr`, inheritance queries via `CXXBasePaths`.
  - Dynamic extent support for `new[]` sizing and array destructor/constructor repetition.
- Integration role:
  - This is the main bridge from AST call sites into either inlined interprocedural exploration or conservative modeling.
  - It also sequences checker callbacks across call lifecycle stages: pre-call, eval, post-call, post-stmt, ObjC-specific, allocator-specific.
  - CTU logic (`ctuBifurcate`) wires cross-translation-unit analysis into normal inlining flow.
- Risks:
  - Call-exit sequencing is context-sensitive and brittle; incorrect `LocationContext`/block restoration can corrupt path progression.
  - Dynamic-dispatch bifurcation intentionally duplicates paths; precision/performance balance depends heavily on analyzer options.
  - Array constructor/destructor repetition relies on custom state traits and element counts; stale traits would cause mis-modeled loops or missed cleanup.
  - Conservative invalidation on non-inlined calls may hide aliasing/object-lifetime bugs or over-escape symbols.
- Study notes:
  - Read `processCallExit()` as the canonical return pipeline: `CallExitBegin` -> bind return / constructed object -> purge dead -> `CallExitEnd` -> checker post-callbacks -> enqueue caller continuation.
  - `mayInlineDecl()` is static policy; `mayInlineCallKind()` and `shouldInlineCall()` add dynamic/contextual constraints.
  - `bindReturnValue()` is the conservative counterpart to inlined return binding and also models `new` heap symbols plus dynamic extents.

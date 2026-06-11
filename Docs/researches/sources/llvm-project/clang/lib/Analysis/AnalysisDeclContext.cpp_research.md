# Research: sources/llvm-project/clang/lib/Analysis/AnalysisDeclContext.cpp

Source group: `group-004843-0becfb985532`
Grouped report: `Docs/researches/groups/group-004843-0becfb985532_research.md`

## `sources/llvm-project/clang/lib/Analysis/AnalysisDeclContext.cpp`
- Purpose: owns per-`Decl` analysis state for path-sensitive analysis, especially lazy body lookup, CFG construction, parent mapping, block-capture discovery, and `LocationContext`/`StackFrame` identity management.
- Important symbols/configuration:
  - `AnalysisDeclContext` stores `D`, `cfgBuildOptions`, lazily built `cfg`/`completeCFG`, `cfgStmtMap`, reachability analysis, `ParentMap`, forced block-expression bookkeeping, referenced block vars, and arbitrary `ManagedAnalysis` instances.
  - Constructors always wire `cfgBuildOptions.forcedBlkExprs` to the instance field so CFG building can fill forced-expression block mappings.
  - `AnalysisDeclContextManager` centralizes `CFG::BuildOptions` flags such as `PruneTriviallyFalseEdges`, `AddImplicitDtors`, `AddInitializers`, `AddTemporaryDtors`, `AddLifetime`, `AddLoopExit`, `AddScopes`, `AddStaticInitBranches`, `AddCXXNewAllocator`, `AddRichCXXConstructors`, `MarkElidedCXXConstructors`, and `AddVirtualBaseBranches`.
  - `getBody(bool&)` handles `FunctionDecl`, `ObjCMethodDecl`, `BlockDecl`, `FunctionTemplateDecl`, and file-scope `VarDecl` initializers; it also unwraps `CoroutineBodyStmt` and can replace real bodies with `BodyFarm` synthesized ones.
  - `getSelfDecl()` supports Objective-C methods, Objective-C `self` captured by blocks, and `self` captured inside lambda-related `CXXMethodDecl`s.
  - `getCFG()` vs `getUnoptimizedCFG()` separate pruned and unpruned CFG construction; both are one-shot caches and both null out the CFG observer after first build.
  - `LocationContextManager::getStackFrame()` interns stack frames via `llvm::FoldingSet`, making `(analysis context, parent, data, callsite, block, counters)` the identity.
- Dependencies:
  - Heavy AST/CFG integration: `Decl`, `Stmt`, `ParentMap`, `CFG`, `CFGStmtMap`, `CFGReachabilityAnalysis`, `BodyFarm`, `SourceManager`.
  - Uses LLVM containers/utilities: `DenseMap`, `FoldingSet`, `SmallPtrSet`, `SaveAndRestore`, `BumpPtrAllocator`, `raw_ostream`.
- Integration role:
  - This is the central bridge from AST declarations to analyzer-ready control-flow/state-tracking structures.
  - Downstream analyses can attach custom `ManagedAnalysis` objects keyed by opaque tags through `getAnalysisImpl`.
  - `LocationContext` stack dumping and JSON printing support diagnostics/debug output.
  - `getReferencedBlockVars()` exposes block captures plus referenced nonlocal vars for block analysis.
- Risks:
  - Many APIs assume supported decl kinds; `getBody()` ends in `llvm_unreachable("unknown code decl")`.
  - CFG observer is intentionally single-use; callers expecting repeated observation across `getCFG()` and `getUnoptimizedCFG()` will not get it.
  - Manual ownership (`delete forcedBlkExprs`, `ReferencedBlockVars`, `ManagedAnalyses`) mixes raw pointers with smart pointers and depends on correct lazy-allocation discipline.
  - `dumpCFG()` dereferences `getCFG()` without a null check.
  - `FindBlockDeclRefExprsVals` tracks `IgnoredContexts` but visible code never consults it, so nested-block traversal behavior should be read carefully if debugging capture inflation.
- Study notes:
  - Follow the lifecycle: `AnalysisDeclContextManager::getContext()` canonicalizes `FunctionDecl` bodies before interning contexts.
  - Pay attention to synthetic statements: parent links are retrofitted into `ParentMap` after CFG creation via `addParentsForSyntheticStmts`.
  - `isBodyAutosynthesizedFromModelFile()` distinguishes synthesized bodies that still have valid source locations, which likely matters for diagnostics/model attribution.

# Research: sources/llvm-project/clang/include/clang/Analysis/AnalysisDeclContext.h

Source group: `group-004778-9df78a290a8f`
Grouped report: `Docs/researches/groups/group-004778-9df78a290a8f_research.md`

## `sources/llvm-project/clang/include/clang/Analysis/AnalysisDeclContext.h`
- Purpose: central context object for per-declaration analysis state, CFG construction, managed analyses, synthesized bodies, and location-stack modeling.
- Important symbols: `ManagedAnalysis` defines the tag/create protocol for lazily cached analyses; `AnalysisDeclContext` owns CFGs, `CFGStmtMap`, `ParentMap`, reachability analysis, bump allocator, and build options; `getAnalysis<T>()` lazily instantiates analysis objects by tag; `LocationContext` and `StackFrame` model call-stack contexts; `AnalysisDeclContextManager` caches contexts per `Decl` and owns `BodyFarm` plus `LocationContextManager`.
- Dependencies/integration: this is the hub that ties AST declarations, CFG construction, body synthesis, per-analysis caches, and interprocedural stack modeling together.
- Risks/study notes: analysis results are heavily cache-backed and lifetime-bound to the manager; CFG build options materially affect downstream analyses; `ManagedAnalyses` is stored behind an opaque map entry, so tag uniqueness is critical.

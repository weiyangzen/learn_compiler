# Research: sources/llvm-project/clang/include/clang/Analysis/BodyFarm.h

Source group: `group-004778-9df78a290a8f`
Grouped report: `Docs/researches/groups/group-004778-9df78a290a8f_research.md`

## `sources/llvm-project/clang/include/clang/Analysis/BodyFarm.h`
- Purpose: factory/cache for synthesized function and Objective-C method bodies used during analysis.
- Important symbols: `BodyFarm::getBody(const FunctionDecl *)` and `getBody(const ObjCMethodDecl *)`; `BodyMap` caches `std::optional<Stmt *>` per `Decl`.
- Dependencies/integration: owned by `AnalysisDeclContextManager`; can delegate to a `CodeInjector` for externally provided bodies.
- Risks/study notes: synthesized bodies can change analysis coverage significantly; use of `optional<Stmt *>` means both “cached miss” and “cached body” are represented explicitly.

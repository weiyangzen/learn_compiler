# Research: sources/llvm-project/clang/include/clang/Analysis/CFG.h

Source group: `group-004778-9df78a290a8f`
Grouped report: `Docs/researches/groups/group-004778-9df78a290a8f_research.md`

## `sources/llvm-project/clang/include/clang/Analysis/CFG.h`
- Purpose: defines Clang’s source-level intra-procedural CFG representation and build configuration.
- Important symbols: `CFGElement` and its wrappers model statements, constructors, record-typed calls, initializers, scope markers, lifetime markers, temporary/full-expression cleanup, loop exits, cleanup functions, and multiple destructor forms; `CFGTerminator` distinguishes branch kinds; `CFGBlock` stores elements, label, terminator, loop-target metadata, predecessor/successor edges, and filtered iterators; `CFG::BuildOptions` controls CFG richness (`AddImplicitDtors`, `AddLifetime`, `AddScopes`, `AddLoopExit`, `AddVirtualBaseBranches`, etc.); `CFG` owns entry/exit blocks, synthetic `DeclStmt` mappings, and graph-printing hooks.
- Dependencies/integration: built from AST plus `ASTContext`; consumed by most analyses in this subset through `AnalysisDeclContext`; LLVM `GraphTraits` specializations make CFGs usable with generic graph algorithms.
- Risks/study notes: successor ordering is semantically meaningful and documented; some successors may be null or optimized away; richer element kinds only exist when the corresponding build flags are enabled; block element storage is reverse-oriented internally, so iterator semantics matter.

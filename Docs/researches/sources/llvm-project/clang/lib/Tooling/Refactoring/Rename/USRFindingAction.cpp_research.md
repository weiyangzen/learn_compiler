# Research: sources/llvm-project/clang/lib/Tooling/Refactoring/Rename/USRFindingAction.cpp

Source group: `group-005009-8f97c4c16e5b`
Grouped report: `Docs/researches/groups/group-005009-8f97c4c16e5b_research.md`

## `sources/llvm-project/clang/lib/Tooling/Refactoring/Rename/USRFindingAction.cpp`
- Purpose: computes the canonical declaration plus the full set of rename-relevant USRs for offsets or qualified names.
- Important symbols: `getCanonicalSymbolDeclaration()` rewrites ctor/dtor selections to the parent class; `AdditionalUSRFinder` expands a seed declaration into related USRs for overridden methods, instantiated methods, ctors/dtors, class/function/variable templates, and specializations; `NamedDeclFindingConsumer` drives lookup from offsets or names and records spelling names plus USR lists.
- Dependencies: uses `RecursiveASTVisitor`, AST template/specialization APIs, and `getUSRForDecl()`/`getNamedDeclAt()`/`getNamedDeclFor()`.
- Integration: this is the discovery phase for `clang-rename` style tooling, preparing `PrevNames` and `USRList` consumed later by renaming actions.
- Risks: behavior is intentionally broad and can rename more than the immediate declaration; error handling is mixed between diagnostics and “force” fallback; several comments indicate unresolved cases such as template instantiation canonicalization and surprising `VarTemplateSpecializationDecl` inputs.
- Study notes: `Find()` first traverses the full AST to cache virtual/instantiated methods, then applies declaration-kind-specific expansion logic; that up-front traversal cost is part of rename correctness for inheritance/template cases.

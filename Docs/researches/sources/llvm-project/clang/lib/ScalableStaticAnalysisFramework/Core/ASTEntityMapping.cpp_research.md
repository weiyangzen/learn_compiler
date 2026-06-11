# Research: sources/llvm-project/clang/lib/ScalableStaticAnalysisFramework/Core/ASTEntityMapping.cpp

Source group: `group-004958-997bc262123f`
Grouped report: `Docs/researches/groups/group-004958-997bc262123f_research.md`

## `sources/llvm-project/clang/lib/ScalableStaticAnalysisFramework/Core/ASTEntityMapping.cpp`
- Purpose: maps AST declarations to stable SSAF `EntityName`s based on Clang USRs plus suffix conventions.
- Important symbols: `getEntityName`, `getEntityNameForReturn`; suffix `1..n` for parameters, suffix `"0"` for function returns.
- Dependencies/integration: uses `clang::index::generateUSRForDecl`, `EntityName`, and AST decl filtering.
- Risks/study notes: implicit decls, builtins, unsupported decl kinds, and decls without a USR are dropped; parameter identity depends on parent function USR plus function-scope index, so USR stability is foundational.

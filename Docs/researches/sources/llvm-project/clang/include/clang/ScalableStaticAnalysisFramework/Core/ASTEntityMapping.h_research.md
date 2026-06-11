# Research: sources/llvm-project/clang/include/clang/ScalableStaticAnalysisFramework/Core/ASTEntityMapping.h

Source group: `group-004808-4349ccab312c`
Grouped report: `Docs/researches/groups/group-004808-4349ccab312c_research.md`

## `sources/llvm-project/clang/include/clang/ScalableStaticAnalysisFramework/Core/ASTEntityMapping.h`
- Purpose: maps AST declarations to stable SSAF `EntityName`s, including special handling for function returns.
- Important symbols: `getEntityName(const Decl *)`, `getEntityNameForReturn(const FunctionDecl *)`.
- Dependencies/integration/risk: depends on Clang AST declarations and `EntityName`; comments clearly bound supported declaration kinds and exclude implicit/builtin decls, so unsupported cases intentionally return `nullopt`.

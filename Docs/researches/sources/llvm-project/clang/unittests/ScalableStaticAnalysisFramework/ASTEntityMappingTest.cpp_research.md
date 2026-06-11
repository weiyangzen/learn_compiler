# Research: sources/llvm-project/clang/unittests/ScalableStaticAnalysisFramework/ASTEntityMappingTest.cpp

Source group: `group-006125-0a09cce09b5c`
Grouped report: `Docs/researches/groups/group-006125-0a09cce09b5c_research.md`

## `sources/llvm-project/clang/unittests/ScalableStaticAnalysisFramework/ASTEntityMappingTest.cpp`
- Purpose: tests SSAF entity-name extraction from AST declarations.
- Important symbols: `getEntityName`, `getEntityNameForReturn`, helper finders from `FindDecl.h`, matcher-based lookup for implicit decls/builtins.
- Key coverage: supported decl kinds (`FunctionDecl`, `VarDecl`, `ParmVarDecl`, `RecordDecl`, `FieldDecl`), unsupported/null cases, builtin functions, implicit lambda record decls, function-return entities, and redeclaration stability.
- Dependencies: SSAF core mapping header, AST matchers, tooling AST construction.
- Integration role: entity mapping is foundational for all SSAF summaries keyed by stable entity identity.
- Risks/study notes: tests confirm unsupported entities intentionally yield `std::nullopt`; redeclaration consistency is important because summaries and link-time merges depend on canonical naming.

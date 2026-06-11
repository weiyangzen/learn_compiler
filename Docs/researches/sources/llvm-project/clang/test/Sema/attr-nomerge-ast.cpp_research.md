# Research: sources/llvm-project/clang/test/Sema/attr-nomerge-ast.cpp

Source group: `group-006049-6f7c267cfa1e`
Grouped report: `Docs/researches/groups/group-006049-6f7c267cfa1e_research.md`

## `sources/llvm-project/clang/test/Sema/attr-nomerge-ast.cpp`
Purpose: AST-dump test ensuring `[[clang::nomerge]]` survives redeclarations, inheritance on redecls, and application to function pointers. `FileCheck` expectations focus on `NoMergeAttr` placement in dumped `FunctionDecl`/`VarDecl` nodes; integration role is AST canonicalization rather than pure diagnostics.

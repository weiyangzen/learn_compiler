# Research: sources/llvm-project/clang/test/AST/ast-dump-decl-stmts.cpp

Source group: `group-005014-167549e6fa97`
Grouped report: `Docs/researches/groups/group-005014-167549e6fa97_research.md`

## `sources/llvm-project/clang/test/AST/ast-dump-decl-stmts.cpp`
Purpose: checks when local declarations are wrapped in `DeclStmt` and how multi-declaration statements print. `test_func()` covers local vars and function declarations; file-scope declarations are intentionally noted as not appearing inside `DeclStmt`, and `decltype_fn` adds a trailing-return-type case. Integration is statement/declaration boundary dumping; risk is small but useful for tooling that walks local declaration statements.

# Research: sources/llvm-project/clang/test/AST/ast-dump-decl-context-json.cpp

Source group: `group-005014-167549e6fa97`
Grouped report: `Docs/researches/groups/group-005014-167549e6fa97_research.md`

## `sources/llvm-project/clang/test/AST/ast-dump-decl-context-json.cpp`
Purpose: validates JSON output for declaration context relationships, especially out-of-line definitions reattached to the right namespace/class. Namespace `Test`, nested `NS::Function`, and `S::Method` are checked for `parentDeclContextId`, `previousDecl`, manglings, and nested `CompoundStmt`s. Integration is JSON decl-context metadata, not merely declaration dumping; risk is brittleness to ID/ordering conventions.

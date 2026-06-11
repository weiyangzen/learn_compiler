# Research: sources/llvm-project/clang/test/AST/ast-dump-decl-recovery.cpp

Source group: `group-005014-167549e6fa97`
Grouped report: `Docs/researches/groups/group-005014-167549e6fa97_research.md`

## `sources/llvm-project/clang/test/AST/ast-dump-decl-recovery.cpp`
Purpose: ensures AST recovery after missing semicolons in class member declarations. Namespace `MissingSemicolon` deliberately omits semicolons after `f1() = delete` and `f2()`, and the test checks that `g1`/`g2` still appear as `CXXMethodDecl`s. Integration is parser recovery plus AST completeness; study note: this protects downstream tools that rely on partial ASTs after syntax errors.

# Research: sources/llvm-project/clang/test/AST/ast-dump-constant-expr.cpp

Source group: `group-005014-167549e6fa97`
Grouped report: `Docs/researches/groups/group-005014-167549e6fa97_research.md`

## `sources/llvm-project/clang/test/AST/ast-dump-constant-expr.cpp`
Purpose: checks `ConstantExpr` nodes produced by calling `consteval` functions inside a method body, including serialization notes for unsupported APValue kinds. `Test::test()` casts several calls to `void`, and checks exact `ConstantExpr` values for int, float, complex, and `__int128`; commented-out cases document missing array/struct/union support. Integration is constant-evaluation result embedding in expression AST; study note: the `FIXME`s mark current serializer limitations.

# Research: sources/llvm-project/clang/test/CXX/dcl.decl/dcl.init/dcl.init.ref/p4-ast.cpp

Source group: `group-005092-83e5d8519f24`
Grouped report: `Docs/researches/groups/group-005092-83e5d8519f24_research.md`

## `sources/llvm-project/clang/test/CXX/dcl.decl/dcl.init/dcl.init.ref/p4-ast.cpp`
Purpose: AST-shape test for binding a `noexcept` function or conversion result to a non-`noexcept` function reference. `FileCheck` expects `ImplicitCastExpr <NoOp>` and a user-defined conversion path from `X::operator ref()`. Integration is AST fidelity rather than plain diagnostics.

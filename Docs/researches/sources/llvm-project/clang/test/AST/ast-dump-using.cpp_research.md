# Research: sources/llvm-project/clang/test/AST/ast-dump-using.cpp

Source group: `group-005031-4251dbe5ccfd`
Grouped report: `Docs/researches/groups/group-005031-4251dbe5ccfd_research.md`

## `sources/llvm-project/clang/test/AST/ast-dump-using.cpp`
Purpose: tests ordinary `using` declarations and their reuse in types and variable template references. Important symbols are `using a::S`, reused `UsingType` nodes in typedefs `f`/`e`, `using a::x`, and the `DeclRefExpr` to `x<int>` through a `UsingShadow`. Integration role: regression coverage for sharing and referencing `UsingType`/`UsingShadowDecl` objects in the AST.

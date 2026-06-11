# Research: sources/llvm-project/clang/test/Index/cxx17-if-with-initializer.cpp

Source group: `group-005829-6ad39068cf29`
Grouped report: `Docs/researches/groups/group-005829-6ad39068cf29_research.md`

## `sources/llvm-project/clang/test/Index/cxx17-if-with-initializer.cpp`
Purpose: AST exposure test for `if` statements with an initializer in C++17. Integration: it checks the `IfStmt`, inner `DeclStmt`, `VarDecl`, and subsequent `DeclRefExpr`, so it documents how libclang surfaces the split initializer/condition structure.

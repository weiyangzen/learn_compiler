# Research: sources/llvm-project/clang/test/AST/ast-dump-undeduced-expr.cpp

Source group: `group-005031-4251dbe5ccfd`
Grouped report: `Docs/researches/groups/group-005031-4251dbe5ccfd_research.md`

## `sources/llvm-project/clang/test/AST/ast-dump-undeduced-expr.cpp`
Purpose: crash/regression test for malformed placeholder deduction in a class static data member. The key symbol is invalid `static constexpr auto Bar = ;`, and the only required AST property is that `VarDecl` survives and is marked `invalid` with type `const auto`. Study note: this is an error-recovery sentinel, not a semantic feature test.

# Research: sources/llvm-project/clang/test/SemaCXX/cxx2b-ast-print.cpp

Source group: `group-006069-2f5f4099b636`
Grouped report: `Docs/researches/groups/group-006069-2f5f4099b636_research.md`

## `sources/llvm-project/clang/test/SemaCXX/cxx2b-ast-print.cpp`
Purpose: AST-printer test for C++23 placeholder type constructions like `auto(x)`, `auto{x}`, `decltype(auto)(y)`, and template-template-id constructions. Important symbols are `CHECK` lines validating printed spellings for direct-init, list-init, and `new` expressions involving placeholders. Integration role is printer fidelity after semantic deduction.

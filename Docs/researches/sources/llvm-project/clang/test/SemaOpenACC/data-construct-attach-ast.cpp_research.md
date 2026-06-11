# Research: sources/llvm-project/clang/test/SemaOpenACC/data-construct-attach-ast.cpp

Source group: `group-006088-5d6ec0445e2a`
Grouped report: `Docs/researches/groups/group-006088-5d6ec0445e2a_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/data-construct-attach-ast.cpp`
Purpose: AST regression test for `attach` on `data` constructs, with template instantiation and PCH replay. `NormalUses` and `TemplUses` verify `OpenACCDataConstruct` plus an `attach` clause containing a pointer parameter expression. Integration role: confirms `attach` is represented uniformly for plain and dependent pointer operands. Study note: intentionally minimal and focused on clause-node shape.

# Research: sources/llvm-project/clang/test/ASTMerge/asm/test.cpp

Source group: `group-005033-94d3aa124d8a`
Grouped report: `Docs/researches/groups/group-005033-94d3aa124d8a_research.md`

## `sources/llvm-project/clang/test/ASTMerge/asm/test.cpp`
AST-merge harness importing the asm function TU and then calling the imported functions. Expected-no-diagnostics means the main contract is that inline asm nodes survive PCH import/merge well enough for sema and codegen preparation.

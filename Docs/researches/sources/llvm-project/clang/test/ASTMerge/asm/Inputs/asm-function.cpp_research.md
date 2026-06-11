# Research: sources/llvm-project/clang/test/ASTMerge/asm/Inputs/asm-function.cpp

Source group: `group-005033-94d3aa124d8a`
Grouped report: `Docs/researches/groups/group-005033-94d3aa124d8a_research.md`

## `sources/llvm-project/clang/test/ASTMerge/asm/Inputs/asm-function.cpp`
Input TU containing two functions with GNU inline asm, one using named operands and constraints (`"=la"`, `"0"`, `"c"`) and one simpler register move/increment asm. The important dependency is AST import support for `AsmStmt` details, especially constraints, clobbers, and labels.

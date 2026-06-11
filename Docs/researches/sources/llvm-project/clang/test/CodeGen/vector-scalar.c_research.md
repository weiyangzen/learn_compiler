# Research: sources/llvm-project/clang/test/CodeGen/vector-scalar.c

Source group: `group-005776-1bf0a72588ea`
Grouped report: `Docs/researches/groups/group-005776-1bf0a72588ea_research.md`

## `sources/llvm-project/clang/test/CodeGen/vector-scalar.c`
Purpose: checks that scalar arithmetic with vector types lowers by splatting the scalar operand. Symbols `uchar4`, `uchar4_ext`, and functions `add2`, `sub2`, `mul2`, `div2`, `div3_ext`; risk is accidental scalarization or wrong signedness on division.

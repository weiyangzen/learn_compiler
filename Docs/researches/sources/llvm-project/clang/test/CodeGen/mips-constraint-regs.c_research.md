# Research: sources/llvm-project/clang/test/CodeGen/mips-constraint-regs.c

Source group: `group-005770-f56b703faac1`
Grouped report: `Docs/researches/groups/group-005770-f56b703faac1_research.md`

## `sources/llvm-project/clang/test/CodeGen/mips-constraint-regs.c`
Purpose: checks MIPS inline asm register constraints `c`, `l`, and `x`. Key symbols/config: asm blocks for general register/address, `lo`, and combined `hi/lo`, expected LLVM asm constraint strings, and nounwind attr; integration role is frontend constraint-lowering coverage; study note is output types widen appropriately (`i64` for `=x`) to model paired special registers.

# Research: sources/llvm-project/clang/test/CodeGen/mips-inline-asm.c

Source group: `group-005770-f56b703faac1`
Grouped report: `Docs/researches/groups/group-005770-f56b703faac1_research.md`

## `sources/llvm-project/clang/test/CodeGen/mips-inline-asm.c`
Purpose: basic MIPS inline-asm lowering for ordinary memory operands, `ZC`, `R`, and explicit clobbers. Key symbols/config: global `data`, functions `m`, `ZC`, `R`, and `additionalClobberedRegisters`, with expected LLVM asm constraints like `*m`, `*^ZC`, `*R`; integration role is inline-asm operand/clobber lowering coverage; risk/study note is the additional clobber test proves special accumulator names map into the IR clobber list.

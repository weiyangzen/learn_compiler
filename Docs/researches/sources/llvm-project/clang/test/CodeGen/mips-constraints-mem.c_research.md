# Research: sources/llvm-project/clang/test/CodeGen/mips-constraints-mem.c

Source group: `group-005770-f56b703faac1`
Grouped report: `Docs/researches/groups/group-005770-f56b703faac1_research.md`

## `sources/llvm-project/clang/test/CodeGen/mips-constraints-mem.c`
Purpose: validates MIPS inline asm memory constraint `R`. Key symbols/config: `lwl/lwr` sequence, `"=r"` output plus `"R"(*p)` input, and resulting `*R` memory constraint in IR; integration role is memory-operand constraint coverage; study note is this constraint is about address form legality for non-macro loads/stores.

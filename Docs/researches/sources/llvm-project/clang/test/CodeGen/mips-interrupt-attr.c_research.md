# Research: sources/llvm-project/clang/test/CodeGen/mips-interrupt-attr.c

Source group: `group-005770-f56b703faac1`
Grouped report: `Docs/researches/groups/group-005770-f56b703faac1_research.md`

## `sources/llvm-project/clang/test/CodeGen/mips-interrupt-attr.c`
Purpose: checks MIPS interrupt attribute parsing and lowering. Key symbols/config: `interrupt("vector=...")` for `sw0/sw1/hw0..hw5` plus bare `interrupt` mapping to `eic`, and resulting IR `"interrupt"="..."` attrs; integration role is target attribute lowering coverage for ISR declarations; study note is the vector string is canonicalized into a shorter attr value.

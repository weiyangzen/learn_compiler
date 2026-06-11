# Research: sources/llvm-project/clang/test/Sema/ms-inline-asm.c

Source group: `group-006055-c05e045d60a9`
Grouped report: `Docs/researches/groups/group-006055-c05e045d60a9_research.md`

## `sources/llvm-project/clang/test/Sema/ms-inline-asm.c`
- Purpose: large regression suite for MS inline asm parsing on x86.
- Key symbols: asm blocks in `f`, `rdar15318432`, `t2`-`t12`; tests directives, expression parsing, symbol lookup, memory operands, naked-function restrictions, label scoping, and goto crossing.
- Integration/risk/study: highly parser-sensitive and label-scope-sensitive; valuable for studying Clang’s Intel/MS asm frontend rather than LLVM IR generation.

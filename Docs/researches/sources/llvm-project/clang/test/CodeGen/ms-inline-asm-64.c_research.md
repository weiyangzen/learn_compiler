# Research: sources/llvm-project/clang/test/CodeGen/ms-inline-asm-64.c

Source group: `group-005771-3f8422d39942`
Grouped report: `Docs/researches/groups/group-005771-3f8422d39942_research.md`

## `sources/llvm-project/clang/test/CodeGen/ms-inline-asm-64.c`
Purpose: x86_64 MS asm regression suite for offsets, local aggregate fields, direct/indirect call operands, and `movdir64b`. Key symbols are `t1`-`t5`, `t47`, `bar`, `fptr`, and `t3_type`. Integration role is 64-bit `-fasm-blocks` parsing and operand rewriting; risks are symbol-address handling, field-offset calculation, and modern instruction memory operands.

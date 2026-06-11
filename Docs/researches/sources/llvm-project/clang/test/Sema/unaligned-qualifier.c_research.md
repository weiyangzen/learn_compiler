# Research: sources/llvm-project/clang/test/Sema/unaligned-qualifier.c

Source group: `group-006057-871369dad0fa`
Grouped report: `Docs/researches/groups/group-006057-871369dad0fa_research.md`

## `sources/llvm-project/clang/test/Sema/unaligned-qualifier.c`
- Purpose: checks MS extension qualifier `__unaligned` participates in type identity.
- Important symbols/configuration: redeclaring `p1` first as `int __unaligned *` then as plain `int *`.
- Dependencies/integration: `%clang_cc1 -fms-extensions -verify`.
- Risks/study notes: tiny but ABI-relevant on platforms where pointer qualifiers affect calling/data layout rules.

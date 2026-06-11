# Research: sources/llvm-project/clang/test/CodeGen/mips-type-sizes-int128.c

Source group: `group-005770-f56b703faac1`
Grouped report: `Docs/researches/groups/group-005770-f56b703faac1_research.md`

## `sources/llvm-project/clang/test/CodeGen/mips-type-sizes-int128.c`
Purpose: checks target support boundary for `__int128` on MIPS ABIs. Key symbols/config: O32 compile failure with a diagnostic, N32/N64 success returning `16` from `sizeof(__int128)`; integration role is type-system/target-feature coverage; study note is the negative test is as important as the positive one here.

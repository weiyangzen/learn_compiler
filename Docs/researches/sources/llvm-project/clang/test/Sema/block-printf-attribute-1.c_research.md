# Research: sources/llvm-project/clang/test/Sema/block-printf-attribute-1.c

Source group: `group-006050-66f91380c3d0`
Grouped report: `Docs/researches/groups/group-006050-66f91380c3d0_research.md`

## `sources/llvm-project/clang/test/Sema/block-printf-attribute-1.c`
Purpose: format-attribute validation on blocks. Important symbols `b`, `z`, and `vprintf_scanf` cover bad format index selection, call-site format warnings, and coexistence of multiple format attributes (`printf` + `scanf`) on a block type/literal pair. Integration role: ensures attribute metadata attaches to block signatures just like functions.

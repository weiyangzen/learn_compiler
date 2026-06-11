# Research: sources/llvm-project/clang/test/Sema/PowerPC/aix-attr-align.c

Source group: `group-006041-20cea94e63dc`
Grouped report: `Docs/researches/groups/group-006041-20cea94e63dc_research.md`

## `sources/llvm-project/clang/test/Sema/PowerPC/aix-attr-align.c`
Purpose: AIX ABI-compatibility warnings for over-aligned struct members and by-value passing. Important symbols are structs `R`, `S`, `T`, calls to `baz`, `jaz`, `vararg_baz`, and `static_baz`, plus the expected call-site note on `s`. Role: distinguishes harmless local/member alignment from ABI-risky byval calls; study note: only the byval path should warn.

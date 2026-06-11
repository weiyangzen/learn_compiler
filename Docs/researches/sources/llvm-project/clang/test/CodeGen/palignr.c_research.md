# Research: sources/llvm-project/clang/test/CodeGen/palignr.c

Source group: `group-005772-78372921834f`
Grouped report: `Docs/researches/groups/group-005772-78372921834f_research.md`

## `sources/llvm-project/clang/test/CodeGen/palignr.c`
Purpose: backend codegen test for SSSE3 `palignr` builtin lowering and canonicalization of edge immediates.  
Important symbols/configuration: `_mm_alignr_epi8` macro over `__builtin_ia32_palignr128`, functions `align1`-`align4`; checks `palignr`, `psrldq`, or zeroing behavior depending on immediate.  
Dependencies/integration: x86 builtin lowering and late instruction selection/combining.  
Risks/study notes: immediate-specific behavior matters; 16, 17, and 32 intentionally canonicalize away from plain `palignr`.

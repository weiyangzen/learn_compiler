# Research: sources/llvm-project/clang/test/CodeGen/packed-structure.c

Source group: `group-005772-78372921834f`
Grouped report: `Docs/researches/groups/group-005772-78372921834f_research.md`

## `sources/llvm-project/clang/test/CodeGen/packed-structure.c`
Purpose: detailed test of `packed`, `aligned`, and `#pragma pack` effects on struct/member alignment, load alignment, and memcpy alignment.  
Important symbols/configuration: structs `s0`-`s3`, globals computing alignments, accessors/copy helpers, and `test3` for `packed, aligned` interaction.  
Dependencies/integration: record layout plus CodeGen’s chosen IR alignment for field accesses and aggregate copies.  
Risks/study notes: comments note at least one surprising behavior (`s0_load_y` align 4) and historical instability; good file when investigating packed-struct miscompiles.

# Research: sources/llvm-project/clang/test/CodeGen/2003-11-20-Bitfields.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2003-11-20-Bitfields.c`
Purpose: similar layout/access regression with array after bitfield-containing prefix. Key code writes `cachel->font_specified[0] = 0;`; risk is offset computation around bitfields.

# Research: sources/llvm-project/clang/test/Headers/arm-cmse-header.c

Source group: `group-005825-171d2fe05841`
Grouped report: `Docs/researches/groups/group-005825-171d2fe05841_research.md`

## `sources/llvm-project/clang/test/Headers/arm-cmse-header.c`
- Purpose: Positive counterpart to the CMSE header gating test, built with `-mcmse`.
- Notes: `func` exercises all TT/TTT/TTA/TTAT variants for pointers and function pointers; integration role is proving `<arm_cmse.h>` exposes the full API only under the proper target mode.

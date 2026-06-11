# Research: sources/llvm-project/clang/test/Headers/float16.c

Source group: `group-005825-171d2fe05841`
Grouped report: `Docs/researches/groups/group-005825-171d2fe05841_research.md`

## `sources/llvm-project/clang/test/Headers/float16.c`
- Purpose: Verifies IEC 60559 half-precision macro exposure from `<float.h>` when `__STDC_WANT_IEC_60559_TYPES_EXT__` is requested.
- Notes: Checks `FLT16_*` macros against compiler builtins on AArch64; this is header-surface validation for optional extended floating types.

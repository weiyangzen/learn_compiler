# Research: sources/llvm-project/clang/test/CodeGen/arm-cmse.c

Source group: `group-005739-cf67c06400b0`
Grouped report: `Docs/researches/groups/group-005739-cf67c06400b0_research.md`

## `sources/llvm-project/clang/test/CodeGen/arm-cmse.c`
Purpose: direct builtin smoke test for `__builtin_arm_cmse_TT`, `TTT`, `TTA`, and `TTAT`. Each wrapper must map straight to the corresponding LLVM intrinsic. This is the narrowest frontend mapping test; risk is builtin name-to-intrinsic drift.

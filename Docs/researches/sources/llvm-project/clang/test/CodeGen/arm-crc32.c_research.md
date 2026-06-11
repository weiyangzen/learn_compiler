# Research: sources/llvm-project/clang/test/CodeGen/arm-crc32.c

Source group: `group-005739-cf67c06400b0`
Grouped report: `Docs/researches/groups/group-005739-cf67c06400b0_research.md`

## `sources/llvm-project/clang/test/CodeGen/arm-crc32.c`
Purpose: validates ARM CRC builtins both for feature gating and IR lowering. The file checks that `__builtin_arm_crc32b` errors without `+crc`, while the various `crc32*` and `crc32c*` builtins lower to the right LLVM intrinsics; 64-bit forms explicitly split the input into two 32-bit chunks and chain word CRC operations. Risk is inconsistent diagnostics or incorrect 64-bit decomposition.

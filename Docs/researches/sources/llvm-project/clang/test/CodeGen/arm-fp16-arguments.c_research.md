# Research: sources/llvm-project/clang/test/CodeGen/arm-fp16-arguments.c

Source group: `group-005739-cf67c06400b0`
Grouped report: `Docs/researches/groups/group-005739-cf67c06400b0_research.md`

## `sources/llvm-project/clang/test/CodeGen/arm-fp16-arguments.c`
Purpose: checks argument/return ABI for `__fp16` and `_Float16` under soft, hard, and `-fnative-half-arguments-and-returns`. All variants use IR type `half`, but hard-float functions get `arm_aapcs_vfpcc` while the others keep the normal calling convention. Risk is mixing up source type support with ABI transport rules.

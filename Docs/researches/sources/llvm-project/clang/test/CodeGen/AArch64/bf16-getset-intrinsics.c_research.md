# Research: sources/llvm-project/clang/test/CodeGen/AArch64/bf16-getset-intrinsics.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/bf16-getset-intrinsics.c`
Purpose: checks basic BF16 vector construction/combine/set-lane intrinsics lower to simple bitcasts/shuffles/insertelement. Important functions are `test_vcreate_bf16`, `test_vcombine_bf16`, `test_vset_lane_bf16`, `test_vsetq_lane_bf16`.

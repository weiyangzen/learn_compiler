# Research: sources/llvm-project/clang/test/Sema/aarch64-fp16-target.c

Source group: `group-006041-20cea94e63dc`
Grouped report: `Docs/researches/groups/group-006041-20cea94e63dc_research.md`

## `sources/llvm-project/clang/test/Sema/aarch64-fp16-target.c`
Purpose: ensures AArch64 FP16 intrinsics are available only when the function target enables the needed feature. Important symbols are `vabdh_f16` and functions tagged with `target("fullfp16")`, `target("fp16")`, `target("arch=armv8-a+fp16")`, and `target("+fp16")`, contrasted with `undefined`. Role: target-attribute gating of ACLE intrinsics.

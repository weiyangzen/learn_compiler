# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_set2.c

Source group: `group-005140-992738e4b640`
Grouped report: `Docs/researches/groups/group-005140-992738e4b640_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_set2.c`
Purpose: tests tuple-element replacement for 2-way SVE tuple types via `svset2`.

- Important symbols/config: uses `ATTR` instead of `MODE_ATTR`, but it serves the same SME streaming purpose. Indices are compile-time constants baked into each test and verified by the `insertvalue` slot updated in IR.
- Dependencies/integration: depends on tuple typedefs from `<arm_sve.h>` such as `svint8x2_t`, `svfloat64x2_t`, `svmfloat8x2_t`, `svbfloat16x2_t`. Clang lowers tuple arguments as multiple coerced vector parameters and rebuilds structs with `insertvalue`.
- Risks/study notes: this file is about ABI and aggregate lowering more than instruction selection. It is especially relevant for understanding how SVE tuple types cross function boundaries in C/C++ IR.

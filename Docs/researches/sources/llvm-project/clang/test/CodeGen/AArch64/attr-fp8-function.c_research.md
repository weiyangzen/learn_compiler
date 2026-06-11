# Research: sources/llvm-project/clang/test/CodeGen/AArch64/attr-fp8-function.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/attr-fp8-function.c`
Purpose: checks FP8-related AArch64 intrinsics and their memory-effect attributes. Important symbols are `vcvtq_mf8_f16_fpm`, `svcvtlt2_f16_mf8_fpm`, `svmlalltt_lane_f32_mf8_fpm`, and declarations of `llvm.aarch64.*`; integration role is intrinsic selection plus correct `memory(inaccessiblemem: read/write)` attributes.

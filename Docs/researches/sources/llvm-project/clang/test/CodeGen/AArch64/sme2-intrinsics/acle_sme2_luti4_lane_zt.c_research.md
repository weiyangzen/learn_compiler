# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sme2-intrinsics/acle_sme2_luti4_lane_zt.c

Source group: `group-005116-d910f0223366`
Grouped report: `Docs/researches/groups/group-005116-d910f0223366_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sme2-intrinsics/acle_sme2_luti4_lane_zt.c`
Purpose: single-vector version of `svluti4_lane_zt_*`, checking typed lowering to `llvm.aarch64.sme.luti4.lane.zt.*` for integer, float, bfloat, and mf8 outputs. Its integration role is analogous to the `luti2` lane file but for the `luti4` opcode family; the main study note is that the type system again hinges on a uniform `svuint8_t` index operand plus distinct result types, making it a frontend overload-resolution test more than an algorithmic one.

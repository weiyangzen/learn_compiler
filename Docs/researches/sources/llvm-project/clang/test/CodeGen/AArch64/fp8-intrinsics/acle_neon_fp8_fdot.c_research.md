# Research: sources/llvm-project/clang/test/CodeGen/AArch64/fp8-intrinsics/acle_neon_fp8_fdot.c

Source group: `group-005104-7b850f459fcf`
Grouped report: `Docs/researches/groups/group-005104-7b850f459fcf_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/fp8-intrinsics/acle_neon_fp8_fdot.c`
- Purpose: tests FP8 dot-product ACLE intrinsics lowering for F16 and F32 accumulators, including lane/laneq variants.
- Important symbols/configuration: `vdot*_f16_mf8_fpm`, `vdot*q*_f32_mf8_fpm`; lane immediates are fixed in source (`3`, `7`, `1`) and checked in IR calls to `llvm.aarch64.neon.fp8.fdot2.*` and `.fdot4.*`.
- Dependencies: `arm_neon.h`, features `+neon +bf16 +fp8 +fp8dot2 +fp8dot4`; mem2reg+sroa; both C/C++ modes.
- Integration role: validates frontend selection between 2-way half-precision and 4-way single-precision FP8 dot-product intrinsics and correct FPMR setup.
- Risks/study notes: lane forms sometimes materialize short vectors into 16-byte containers with `llvm.vector.insert`; good file for understanding which source shapes map to `.lane` overloads and how accumulator bitcasts are preserved.

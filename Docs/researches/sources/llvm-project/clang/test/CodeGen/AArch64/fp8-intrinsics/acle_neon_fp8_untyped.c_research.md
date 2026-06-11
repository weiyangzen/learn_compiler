# Research: sources/llvm-project/clang/test/CodeGen/AArch64/fp8-intrinsics/acle_neon_fp8_untyped.c

Source group: `group-005104-7b850f459fcf`
Grouped report: `Docs/researches/groups/group-005104-7b850f459fcf_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/fp8-intrinsics/acle_neon_fp8_untyped.c`
- Purpose: covers “untyped” Neon-style vector operations on FP8 data: lane set/get/dup, table lookup/extract, combine/split, reverse, copy-lane, and LUT instructions.
- Important symbols/configuration: wrappers around `vset_lane`, `vdup`, `vmov`, `vcombine`, `vget_{low,high}`, `vtbl*`, `vtbx*`, `vext*`, `vrev*`, `vcopy*`, `vqtbl*`, `vqtbx*`, `vluti*`; many constant lane/immediate indices are checked.
- Dependencies: `arm_neon.h`, `+neon +lut`; mem2reg+sroa; `REQUIRES: aarch64-registered-target`.
- Integration role: ensures FP8 vector types participate in generic byte-wise Neon operations and map either to pure shuffle IR or AArch64-specific intrinsics like `llvm.aarch64.neon.tbl*`, `tbx*`, and `vluti*`.
- Risks/study notes: this file is especially ABI-sensitive because tuple arguments (`mfloat8x8xN_t`, `mfloat8x16xN_t`) are coerced through aggregate extracts/inserts; useful for studying how Clang lowers tuple vector arguments and table-lookup bounds behavior.

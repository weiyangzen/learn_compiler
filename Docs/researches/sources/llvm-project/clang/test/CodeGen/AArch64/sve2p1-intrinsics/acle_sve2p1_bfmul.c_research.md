# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2p1-intrinsics/acle_sve2p1_bfmul.c

Source group: `group-005157-7c71fadce08c`
Grouped report: `Docs/researches/groups/group-005157-7c71fadce08c_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2p1-intrinsics/acle_sve2p1_bfmul.c`
Purpose: verifies BF16 `svmul` forms with predicate policies `_m`, `_z`, `_x`, plus scalar `_n_` variants, under `+sve-b16b16`. Key details are `MODE_ATTR`, `SVE_ACLE_FUNC`, and the expected IR differences: `_m` lowers to `llvm.aarch64.sve.fmul`, `_z` inserts a zeroing `select`, `_x` lowers to `fmul.u`, and scalar forms splat the scalar with `insertelement`/`shufflevector`. Dependencies are `arm_sve.h`, BF16-capable SVE/SME targets, and `FileCheck`; integration role is checking that ACLE masked-semantics are translated into the correct IR contract, not just the same arithmetic op. Risks: predicate conversion width must match element width, zeroing semantics are easy to regress, and scalar splat lowering is ABI-visible in IR. Study note: compare this file with `bfsub` to see the same predicate-policy pattern reused across arithmetic intrinsics.

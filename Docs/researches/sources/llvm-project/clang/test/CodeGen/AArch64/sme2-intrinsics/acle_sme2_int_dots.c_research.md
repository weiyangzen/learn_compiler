# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sme2-intrinsics/acle_sme2_int_dots.c

Source group: `group-005116-d910f0223366`
Grouped report: `Docs/researches/groups/group-005116-d910f0223366_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sme2-intrinsics/acle_sme2_int_dots.c`
Purpose: broad integer dot-product coverage for signed, unsigned, mixed-sign (`usdot`/`sudot`), 8-bit/16-bit inputs, ZA32/ZA64 accumulators, and multi/single/lane forms. Key mechanisms are `SVE_ACLE_FUNC`, `+sme +sme2 +sme-i16i64`, tuple coercion into `llvm.aarch64.sme.{u,s,us,su}dot*` intrinsics, and `__arm_inout("za")`; study note is that this file is valuable for understanding operand ordering, especially mixed-sign cases where IR operand order differs from source-level mnemonic intuition.

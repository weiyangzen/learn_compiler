# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sme2p1-intrinsics/acle_sme2p1_zero.c

Source group: `group-005121-adf280401d12`
Grouped report: `Docs/researches/groups/group-005121-adf280401d12_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sme2p1-intrinsics/acle_sme2p1_zero.c`
Purpose: verifies ACLE zeroing intrinsics for SME2.1 lower to the expected `llvm.aarch64.sme.zero.za64.*` intrinsics.

Important symbols/configuration: `SVE_ACLE_FUNC(A1,A2) A1##A2` builds names like `svzero_za64_vg1x2`; every function is `__arm_streaming __arm_inout("za")`. `RUN` lines enable `+sme +sme2 +sme2p1` and check both C and C++. Covered forms are `vg1x2`, `vg1x4`, `vg2x1`, `vg2x2`, `vg2x4`, `vg4x1`, `vg4x2`, `vg4x4`.

Dependencies/integration role: depends on `arm_sme.h` and Clang’s ACLE builtin name resolution. This is a narrow CodeGen conformance test for zeroing ZA64 slices/groups.

Risks: only `za64` variants appear here, so regressions in other ZA widths would not be caught by this file; macro-based name construction hides exact spelling errors until preprocessing/CodeGen.

Study notes: this file is useful for seeing the one-to-one mapping from ACLE surface names to LLVM intrinsic spellings; unlike the `readz` tests, there are no type-selector immediates, only the slice index.

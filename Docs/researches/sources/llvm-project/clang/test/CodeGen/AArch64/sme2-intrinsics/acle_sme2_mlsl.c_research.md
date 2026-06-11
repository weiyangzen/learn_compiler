# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sme2-intrinsics/acle_sme2_mlsl.c

Source group: `group-005118-f8a01338b748`
Grouped report: `Docs/researches/groups/group-005118-f8a01338b748_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sme2-intrinsics/acle_sme2_mlsl.c`
- Purpose: validates widening multiply-subtract long lowering for `f16`, `bf16`, `u16`, and `s16` source types into ZA32 accumulators.
- Important symbols/config: uses `SVE_ACLE_FUNC` with `SVE_OVERLOADED_FORMS`; wrappers span multi/multi, single, and lane-indexed forms for `vg2x1/x2/x4`. Unlike `acle_sme2_mls.c`, this file relies on the widening `mlsl` families.
- Dependencies: `<arm_sme.h>` and LLVM intrinsics `fmlsl`, `umlsl`, and `smlsl`, with source vector IR types `nxv8f16`, `nxv8bf16`, and `nxv8i16`.
- Integration role: checks that frontend spellings such as `svmls_za32_*` select the correct widening intrinsic family by source type and signedness. Lane-index tests pin index `7`, matching 16-bit lanes.
- Risks: heavy repetition makes the file fragile to silent drift between CHECK lines and bodies; mixed type families (`f16`, `bf16`, signed, unsigned) share nearly identical wrappers, so wrong intrinsic family selection is a plausible regression.
- Study notes: this is the widening counterpart to `acle_sme2_mls.c`; the distinguishing signal is the `*mlsl*` LLVM intrinsic name and universal ZA32 destination despite varied source types.

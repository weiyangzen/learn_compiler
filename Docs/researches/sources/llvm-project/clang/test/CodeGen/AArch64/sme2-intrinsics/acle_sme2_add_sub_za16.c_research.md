# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sme2-intrinsics/acle_sme2_add_sub_za16.c

Source group: `group-005115-888420f3aefd`
Grouped report: `Docs/researches/groups/group-005115-888420f3aefd_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sme2-intrinsics/acle_sme2_add_sub_za16.c`
- Purpose: checks SME add/sub accumulate intrinsics for 16-bit ZA tiles with fp16 and bf16 tuple operands.
- Important symbols/configuration: `SVE_ACLE_FUNC` handles overloaded names; `RUN` lines vary `+sme-b16b16`, `+sme-f16f16`, and some C++ runs use `+sme-f8f16`. All functions are `__arm_streaming __arm_inout("za")`.
- Dependencies: `<arm_sme.h>` tuple types `svfloat16x{2,4}_t` and `svbfloat16x{2,4}_t`; LLVM intrinsics `llvm.aarch64.sme.add.za16.vg1x{2,4}.*` and `sub.za16.vg1x{2,4}.*`.
- Integration role: fills the 16-bit ZA coverage gap separate from the wider 32/64-bit add tests, with both add and subtract paths and x2/x4 tuple widths.
- Risks: feature toggles differ across run lines, so the test matrix is slightly asymmetric; only accumulate forms are covered, not write-with-second-operand variants.
- Study notes: compare fp16 and bf16 sections: they are structurally identical except for element type and intrinsic suffix, making this file a compact lane-type mapping reference.

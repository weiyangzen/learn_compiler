# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_addhnt.c

Source group: `group-005146-4ecf596bdee1`
Grouped report: `Docs/researches/groups/group-005146-4ecf596bdee1_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_addhnt.c`
- Purpose: Covers narrowing add-high top with an existing narrow destination, `svaddhnt*`.
- Important symbols/config: First operand is already narrow and is updated with narrowed high-half results from the two wider operands; scalar `_n_` forms broadcast the third wide operand. Checks `llvm.aarch64.sve.addhnt.*`.
- Dependencies/integration/risks/study notes: Integration value is ensuring operand ordering and mixed-width signature lowering. Risk is easy misread versus `addhnb`; this one has three operands and preserves a narrow seed/result vector.

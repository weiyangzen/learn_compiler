# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_addlbt.c

Source group: `group-005146-4ecf596bdee1`
Grouped report: `Docs/researches/groups/group-005146-4ecf596bdee1_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_addlbt.c`
- Purpose: Tests `svaddlbt*`, the bottom/top mixed-name variant that widens using the top half selection family.
- Important symbols/config: Only signed forms are present in the visible chunk; `_n_` scalar variants broadcast the second operand. Checks `llvm.aarch64.sve.saddlbt.*`.
- Dependencies/integration/risks/study notes: Integration role is very specific opcode selection. Because only signed forms are shown, do not infer unsigned counterparts from this prompt. Naming is easy to confuse with `addlb` and `addlt`; the test exists to pin that distinction down.

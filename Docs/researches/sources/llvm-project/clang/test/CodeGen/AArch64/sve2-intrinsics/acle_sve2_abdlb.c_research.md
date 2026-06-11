# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_abdlb.c

Source group: `group-005146-4ecf596bdee1`
Grouped report: `Docs/researches/groups/group-005146-4ecf596bdee1_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_abdlb.c`
- Purpose: Tests widening absolute-difference bottom-half intrinsics `svabdlb*`, which return widened differences without an accumulator operand.
- Important symbols/config: Signed/unsigned variants across `8->16`, `16->32`, `32->64`; `_n_` forms splat the second operand scalar. FileCheck targets `llvm.aarch64.sve.sabdlb/uabdlb.*`.
- Dependencies/integration/risks/study notes: Good contrast with `aba/abalb`: same widening theme but two-operand difference result. Risk is that the scalar operand position matters here; this file only exercises scalar second-operand forms.

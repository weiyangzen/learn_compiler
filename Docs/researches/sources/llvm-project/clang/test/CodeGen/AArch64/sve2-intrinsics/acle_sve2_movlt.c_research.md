# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_movlt.c

Source group: `group-005150-7e2c2641f240`
Grouped report: `Docs/researches/groups/group-005150-7e2c2641f240_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_movlt.c`
- Purpose: Covers widening move-top intrinsics `svmovlt_*`.
- Important symbols/configuration: Same compact harness as `movlb.c`, with C/C++ and overloaded-form checks.
- Dependencies/integration: Verifies lowering to `llvm.aarch64.sve.{sshllt,ushllt}` with shift `0`, i.e. top-half widening extraction.
- Risks/study notes: Paired with `movlb.c`, this isolates bottom/top-half selection in widening moves. Any regression would likely appear as wrong intrinsic suffix (`b` vs `t`) or wrong source element width.

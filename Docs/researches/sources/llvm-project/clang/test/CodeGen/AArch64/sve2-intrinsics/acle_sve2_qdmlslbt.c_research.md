# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_qdmlslbt.c

Source group: `group-005151-6dbf77f51f7f`
Grouped report: `Docs/researches/groups/group-005151-6dbf77f51f7f_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_qdmlslbt.c`
- Purpose: covers `svqdmlslbt`, the mixed bottom/top signed saturating doubling multiply-subtract long variant.
- Important symbols/configuration: tests `s16/s32/s64` vector and `_n_*` scalar forms only; uses the standard overloaded-form macro and four `RUN:` combinations.
- Dependencies/integration: expects `llvm.aarch64.sve.sqdmlslbt.*` calls; scalar operands are explicitly splatted in IR before the intrinsic.
- Risks/study notes: no lane coverage here, so this file is narrower than the related `qdmlslb`/`qdmlslt` tests; its main value is opcode-family coverage.

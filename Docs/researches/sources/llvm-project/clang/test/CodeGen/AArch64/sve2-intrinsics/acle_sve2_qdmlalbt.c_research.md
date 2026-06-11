# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_qdmlalbt.c

Source group: `group-005151-6dbf77f51f7f`
Grouped report: `Docs/researches/groups/group-005151-6dbf77f51f7f_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_qdmlalbt.c`
- Purpose: validates `svqdmlalbt`, the signed saturating doubling multiply-accumulate long bottom/top mixed-half variant.
- Important symbols/configuration: same structure as `qdmlalb`, but using the `bt` opcode family; includes plain vector forms and scalar-splat `_n_*` forms for `s16/s32/s64`.
- Dependencies/integration: expects direct lowering to `llvm.aarch64.sve.sqdmlalbt.*`; scalar forms again show Clang’s splat construction before the intrinsic call.
- Risks/study notes: narrower than `qdmlalb.c` because there are no lane forms here; it verifies naming/lowering coverage for this opcode family, not argument validation behavior.

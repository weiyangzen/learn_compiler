# Research: sources/llvm-project/clang/test/Sema/aarch64-neon-immediate-ranges/vcmla.c

Source group: `group-006042-3f2d166bcae9`
Grouped report: `Docs/researches/groups/group-006042-3f2d166bcae9_research.md`

## `sources/llvm-project/clang/test/Sema/aarch64-neon-immediate-ranges/vcmla.c`
- Purpose: validates lane selector bounds for complex multiply-accumulate intrinsics and rotation variants.
- Important symbols/config: covers `vcmla*` and `vcmla_rot90/180/270*` for `f16` and `f32`, including lane and laneq forms; `RUN:` enables `+v8.3a`.
- Dependencies/integration: depends on `<arm_neon.h>` and `<arm_fp16.h>` for complex arithmetic intrinsics introduced with Arm complex-number support.
- Risks/study notes: selector ranges differ between `f16` and `f32` because complex pairs are packed differently; one function named `test_vcmlaq_rot180_laneq_f32` actually calls `vcmlaq_rot90_laneq_f32`, which is notable as visible test content.

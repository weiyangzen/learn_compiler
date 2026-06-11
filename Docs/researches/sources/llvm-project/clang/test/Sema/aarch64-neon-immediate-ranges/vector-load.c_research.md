# Research: sources/llvm-project/clang/test/Sema/aarch64-neon-immediate-ranges/vector-load.c

Source group: `group-006042-3f2d166bcae9`
Grouped report: `Docs/researches/groups/group-006042-3f2d166bcae9_research.md`

## `sources/llvm-project/clang/test/Sema/aarch64-neon-immediate-ranges/vector-load.c`
- Purpose: exhaustive immediate-range validation for lane-indexed load/store-like intrinsics across many element types and tuple vector aggregates.
- Important symbols/config: covers `vld1/2/3/4*_lane_*`, `vld1/2/3/4q_lane_*`, plus AArch64-specific `vldap1*` and `vstl1*` lane forms for 64-bit integer, polynomial, and `f64` types.
- Dependencies/integration: depends on `<arm_neon.h>` and tests wrapper metadata for scalar-pointer plus vector-lane APIs spanning signed/unsigned/float/polynomial/half types.
- Risks/study notes: this is one of the broadest range suites in the set; the same structural rule repeats across tuple arities, making it useful for spotting generator-wide off-by-one bugs in intrinsic headers.

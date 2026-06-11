# Research: sources/llvm-project/clang/test/Sema/aarch64-neon-immediate-ranges/set-lanes-to-value.c

Source group: `group-006042-3f2d166bcae9`
Grouped report: `Docs/researches/groups/group-006042-3f2d166bcae9_research.md`

## `sources/llvm-project/clang/test/Sema/aarch64-neon-immediate-ranges/set-lanes-to-value.c`
- Purpose: validates lane indices for duplication intrinsics that broadcast one selected element across a vector.
- Important symbols/config: covers `vdup_lane_*`, `vdupq_lane_*`, `vdup_laneq_*`, `vdupq_laneq_*` over signed, unsigned, float, and polynomial types.
- Dependencies/integration: depends on `<arm_neon.h>`; the file is the set-lane counterpart to extract/copy tests.
- Risks/study notes: duplication from narrow versus wide source vectors is the key distinction; valid maxima track source vector lane count, not destination width.

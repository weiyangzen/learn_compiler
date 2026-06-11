# Research: sources/llvm-project/clang/test/Sema/aarch64-neon-immediate-ranges/copy-vector-lane.c

Source group: `group-006042-3f2d166bcae9`
Grouped report: `Docs/researches/groups/group-006042-3f2d166bcae9_research.md`

## `sources/llvm-project/clang/test/Sema/aarch64-neon-immediate-ranges/copy-vector-lane.c`
- Purpose: lane-index range test for `vcopy_*` intrinsics across signed, unsigned, polynomial, and floating-point element types.
- Important symbols/config: covers `vcopy_lane_*`, `vcopyq_lane_*`, `vcopy_laneq_*`, `vcopyq_laneq_*`, with destination/source lane indices both validated.
- Dependencies/integration: depends on `<arm_neon.h>` and Clang’s per-overload immediate checking for both lane operands.
- Risks/study notes: this is dual-index coverage, so regressions can hide if only one operand is validated; element width changes the valid lane count throughout.

# Research: sources/llvm-project/clang/test/Sema/aarch64-neon-immediate-ranges/saturating-multiply-accumulate.c

Source group: `group-006042-3f2d166bcae9`
Grouped report: `Docs/researches/groups/group-006042-3f2d166bcae9_research.md`

## `sources/llvm-project/clang/test/Sema/aarch64-neon-immediate-ranges/saturating-multiply-accumulate.c`
- Purpose: checks lane-index bounds for saturating doubling multiply-accumulate/subtract-and-widen intrinsics.
- Important symbols/config: covers `vqdmlal*`, `vqdmlsl*`, scalar helper forms (`vqdmlalh`, `vqdmlals`, `vqdmlslh`, `vqdmlsls`), and high/laneq variants for `s16` and `s32`.
- Dependencies/integration: depends on `<arm_neon.h>` wrappers for widening saturating arithmetic families.
- Risks/study notes: mixes vector, scalar, high-half, and laneq overloads; this is a dense reference for how widening families split between 4-lane/8-lane and 2-lane/4-lane sources.

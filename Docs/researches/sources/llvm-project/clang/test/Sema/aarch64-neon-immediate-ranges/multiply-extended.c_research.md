# Research: sources/llvm-project/clang/test/Sema/aarch64-neon-immediate-ranges/multiply-extended.c

Source group: `group-006042-3f2d166bcae9`
Grouped report: `Docs/researches/groups/group-006042-3f2d166bcae9_research.md`

## `sources/llvm-project/clang/test/Sema/aarch64-neon-immediate-ranges/multiply-extended.c`
- Purpose: immediate-range tests for extended-precision multiply intrinsics on `f32` and `f64`.
- Important symbols/config: covers `vmulx*` vector and scalar forms (`vmulxs`, `vmulxd`) with lane and laneq selectors.
- Dependencies/integration: depends on `<arm_neon.h>` and Clang’s wrapper metadata for extended multiply rather than fused operations.
- Risks/study notes: lane ranges mirror the fused multiply files, so inconsistencies between `vmulx*` and `vfma*` families would be suspicious.

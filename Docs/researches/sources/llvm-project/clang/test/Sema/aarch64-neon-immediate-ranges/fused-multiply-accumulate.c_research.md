# Research: sources/llvm-project/clang/test/Sema/aarch64-neon-immediate-ranges/fused-multiply-accumulate.c

Source group: `group-006042-3f2d166bcae9`
Grouped report: `Docs/researches/groups/group-006042-3f2d166bcae9_research.md`

## `sources/llvm-project/clang/test/Sema/aarch64-neon-immediate-ranges/fused-multiply-accumulate.c`
- Purpose: range checks for non-FP16 fused multiply-add/subtract lane intrinsics on `f32` and `f64`.
- Important symbols/config: covers `vfma*`, `vfms*`, and scalar forms `vfmas/vfmss/vfmad/vfmsd`, with lane/laneq variants.
- Dependencies/integration: depends on `<arm_neon.h>` only; tests wrapper metadata for both 2-lane and 4-lane source vectors.
- Risks/study notes: scalar helper forms should stay aligned with vector forms on legal lane sets; this file can catch divergence between overload families.

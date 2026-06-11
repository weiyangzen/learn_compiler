# Research: sources/llvm-project/clang/test/Sema/aarch64-neon-immediate-ranges/vector-store.c

Source group: `group-006043-630661faf3ea`
Grouped report: `Docs/researches/groups/group-006043-630661faf3ea_research.md`

## `sources/llvm-project/clang/test/Sema/aarch64-neon-immediate-ranges/vector-store.c`
Purpose: checks lane-immediate validation for lane store intrinsics across scalar element types, vector widths, and tuple store widths.

Important symbols/configuration: covers `vst1_lane*`, `vst1q_lane*`, `vst2_lane*`, `vst2q_lane*`, `vst3_lane*`, `vst3q_lane*`, `vst4_lane*`, and `vst4q_lane*` for signed/unsigned integers, polynomial types, `f16/f32/f64`. The immediate always indexes the source vector lane; tuple width affects the intrinsic spelling but not the lane range.

Dependencies/integration: `<arm_neon.h>`, `+neon`, `-verify`. It exercises struct tuple types like `int8x8x3_t`, so it also indirectly depends on correct ACLE aggregate type declarations.

Risks/study notes: because the tuple overload surface is large, this file is useful for catching header-generation regressions. Pointer arguments are dummy placeholders; memory behavior is irrelevant here.

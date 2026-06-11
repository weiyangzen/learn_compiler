# Research: sources/llvm-project/clang/test/Sema/aarch64-neon-immediate-ranges/vector-multiply-by-scalar-and-widen.c

Source group: `group-006043-630661faf3ea`
Grouped report: `Docs/researches/groups/group-006043-630661faf3ea_research.md`

## `sources/llvm-project/clang/test/Sema/aarch64-neon-immediate-ranges/vector-multiply-by-scalar-and-widen.c`
Purpose: verifies immediate-lane range checking for widening multiply-by-scalar NEON intrinsics.

Important symbols/configuration: functions cover `vmull_lane_*`, `vmull_high_lane_*`, `vmull_laneq_*`, and `vmull_high_laneq_*` across `s16/s32/u16/u32`. The valid bounds match source lane count, while invalid cases probe `-1` and the first out-of-range positive index.

Dependencies/integration: uses `<arm_neon.h>` under `+neon` with `-verify`. It complements the accumulate/subtract files by targeting widening multiply specifically.

Risks/study notes: no runtime behavior is checked; only front-end constant-range enforcement is under test. The `high_*` forms still validate against the scalar-source vector’s lane count, not the widened destination width.

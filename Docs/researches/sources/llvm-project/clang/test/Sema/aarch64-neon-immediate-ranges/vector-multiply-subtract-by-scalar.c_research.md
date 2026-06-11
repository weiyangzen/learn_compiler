# Research: sources/llvm-project/clang/test/Sema/aarch64-neon-immediate-ranges/vector-multiply-subtract-by-scalar.c

Source group: `group-006043-630661faf3ea`
Grouped report: `Docs/researches/groups/group-006043-630661faf3ea_research.md`

## `sources/llvm-project/clang/test/Sema/aarch64-neon-immediate-ranges/vector-multiply-subtract-by-scalar.c`
Purpose: semantic regression test for lane-immediate bounds on multiply-subtract intrinsics and their widening forms.

Important symbols/configuration: uses `vmls*`, `vmlsq*`, `vmlsl*`, `vmlsl_high_*`, `vmlsl_laneq_*`, and `vmlsl_high_laneq_*` across `s16/s32/u16/u32/f32`. Structure mirrors the accumulate file: valid low/high indices plus `-1` and max+1 failures.

Dependencies/integration: same Neon test harness setup as neighboring files. It ensures subtract-family wrappers carry the same immediate metadata as accumulate/multiply families.

Risks/study notes: high duplication means maintenance is mechanical, but that duplication is deliberate because each intrinsic spelling can be wired independently in headers/builtins.

# Research: sources/llvm-project/clang/test/Sema/aarch64-neon-immediate-ranges/sqrdmlah-ranges.c

Source group: `group-006042-3f2d166bcae9`
Grouped report: `Docs/researches/groups/group-006042-3f2d166bcae9_research.md`

## `sources/llvm-project/clang/test/Sema/aarch64-neon-immediate-ranges/sqrdmlah-ranges.c`
- Purpose: lane-range validation for saturating rounded doubling multiply-accumulate/subtract-by-element intrinsics.
- Important symbols/config: tests `vqrdmlah*` and `vqrdmlsh*` families, including scalar helper forms and lane/laneq variants for `s16` and `s32`; `RUN:` enables `+v8.1a`.
- Dependencies/integration: depends on `<arm_neon.h>` wrappers for the v8.1 rounded saturating MAC instructions.
- Risks/study notes: scalar helper names (`vqrdmlahs`, `vqrdmlshs`, `vqrdmlahh`, `vqrdmlshh`) are easy to overlook; this file ensures they share the same selector semantics as vector forms.

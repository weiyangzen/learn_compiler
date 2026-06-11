# Research: sources/llvm-project/clang/test/Sema/aarch64-neon-immediate-ranges/dotprod.c

Source group: `group-006042-3f2d166bcae9`
Grouped report: `Docs/researches/groups/group-006042-3f2d166bcae9_research.md`

## `sources/llvm-project/clang/test/Sema/aarch64-neon-immediate-ranges/dotprod.c`
- Purpose: immediate-range validation for NEON dot-product intrinsics when `+dotprod` is enabled.
- Important symbols/config: tests `vdot*_u32` and `vdot*_s32` lane/laneq variants, with legal selector ranges tied to 8-bit source packing (`0..1` or `0..3`).
- Dependencies/integration: `RUN:` enables `+v8.2a +dotprod`; depends on `<arm_neon.h>` definitions for the dot-product extension.
- Risks/study notes: good reference for how lane selectors correspond to grouped byte sublanes rather than accumulator width.

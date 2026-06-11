# Research: sources/llvm-project/clang/test/Sema/aarch64-neon-immediate-ranges/conversions.c

Source group: `group-006042-3f2d166bcae9`
Grouped report: `Docs/researches/groups/group-006042-3f2d166bcae9_research.md`

## `sources/llvm-project/clang/test/Sema/aarch64-neon-immediate-ranges/conversions.c`
- Purpose: validates immediate shift/fraction-bit ranges for scalar and vector conversion intrinsics between float/int types.
- Important symbols/config: tests `vcvt*_n_*` families for `f32`, `f64`, `s32`, `u32`, `s64`, `u64`, using legal ranges `1..32` or `1..64` depending on element width.
- Dependencies/integration: depends on `<arm_neon.h>` wrappers encoding immediate constraints; integrates with constant-expression checking in Sema.
- Risks/study notes: range limits are width-derived and easy to regress if wrappers or builtin metadata drift; this file is a compact reference for those per-type bounds.

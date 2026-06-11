# Research: sources/llvm-project/clang/test/Sema/aarch64-neon-immediate-ranges/luti.c

Source group: `group-006042-3f2d166bcae9`
Grouped report: `Docs/researches/groups/group-006042-3f2d166bcae9_research.md`

## `sources/llvm-project/clang/test/Sema/aarch64-neon-immediate-ranges/luti.c`
- Purpose: range validation for LUTI table-lookup intrinsics, covering 2-bit and 4-bit indexed forms.
- Important symbols/config: tests `vluti2*` and `vluti4*` families for `u8/s8/p8/u16/s16/f16/bf16/p16` and `_x2` aggregate-return variants; `RUN:` enables `+lut +bf16`.
- Dependencies/integration: depends on `<arm_neon.h>` and newer AArch64 LUT extension intrinsic wrappers.
- Risks/study notes: lane selectors here encode lookup-table slice selection, not element positions in the result vector; the mixed scalar/vector table-source patterns are easy places for metadata bugs.

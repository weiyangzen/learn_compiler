# Research: sources/llvm-project/clang/test/Sema/aarch64-neon-immediate-ranges/fp16-scalar.c

Source group: `group-006042-3f2d166bcae9`
Grouped report: `Docs/researches/groups/group-006042-3f2d166bcae9_research.md`

## `sources/llvm-project/clang/test/Sema/aarch64-neon-immediate-ranges/fp16-scalar.c`
- Purpose: immediate-range test for FP16 scalar conversion intrinsics introduced with ARMv8.2-A FP16 support.
- Important symbols/config: tests `vcvth_n_*_*` forms for `s16/s32/s64/u16/u32/u64 <-> f16`, with valid immediate range `1..16`.
- Dependencies/integration: `RUN:` enables `+neon +v8.2a`; includes `<arm_fp16.h>` in addition to `<arm_neon.h>`.
- Risks/study notes: scalar FP16 forms have narrower bounds than 32/64-bit conversion families; this file isolates those rules cleanly.

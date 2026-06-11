# Research: sources/llvm-project/clang/test/Sema/warn-shadow-intrinsics.c

Source group: `group-006060-b3a6baba302d`
Grouped report: `Docs/researches/groups/group-006060-b3a6baba302d_research.md`

## `sources/llvm-project/clang/test/Sema/warn-shadow-intrinsics.c`
Ensures macros from `<emmintrin.h>` do not spuriously trigger `-Wshadow` in freestanding SSE code. The only function uses `_mm_setzero_si128`, `_mm_srli_si128`, `_mm_add_epi64`, and `_mm_slli_si128`. Integration role is preventing noise from intrinsic macro internals.

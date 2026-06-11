# Research: sources/llvm-project/clang/test/Headers/xmmintrin.c

Source group: `group-005827-680b3f1c2f4b`
Grouped report: `Docs/researches/groups/group-005827-680b3f1c2f4b_research.md`

## `sources/llvm-project/clang/test/Headers/xmmintrin.c`
Purpose: mixed include/codegen regression test for `<xmmintrin.h>` on macOS x86_64, with and without modules. Important symbols: `_MM_ALIGN16 char c`, `test_mm_cvtps_pi16` checked for `llvm.x86.sse2.packssdw.128`, `_mm_add_sd` used to verify `xmmintrin.h` exposes `emmintrin.h` content, and hosted-mode `NULL` visibility via `stdlib.h`. Integration role: covers alignment macro semantics, GCC-compat transitive include behavior, module import stability, and one specific lowering detail. Risk/study note: the pack narrowing check is a targeted codegen regression; most of the rest is header plumbing.

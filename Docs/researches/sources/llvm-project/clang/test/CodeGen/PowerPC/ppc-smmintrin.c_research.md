# Research: sources/llvm-project/clang/test/CodeGen/PowerPC/ppc-smmintrin.c

Source group: `group-005174-7b5d3f01ecf3`
Grouped report: `Docs/researches/groups/group-005174-7b5d3f01ecf3_research.md`

## `sources/llvm-project/clang/test/CodeGen/PowerPC/ppc-smmintrin.c`
This is the large SSE4.1 compatibility test for `<smmintrin.h>` on PPC8 and P10. The `test_*` functions cover extract/insert, blend/blendv, sign- and zero-extension converts, min/max/minpos, rounding with FPSCR manipulation, `ptest`-style helpers, 64-bit comparisons, integer multiply, packus, and transitive inclusion of SSSE3; P10 also has specialized `vec_blendv` coverage. It integrates many header algorithms with Altivec/VSX and PPC floating-state intrinsics, so the main risks are feature-sensitive fast paths and exact rounding-state restoration.

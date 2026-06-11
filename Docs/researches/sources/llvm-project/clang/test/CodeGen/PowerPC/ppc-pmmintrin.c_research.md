# Research: sources/llvm-project/clang/test/CodeGen/PowerPC/ppc-pmmintrin.c

Source group: `group-005174-7b5d3f01ecf3`
Grouped report: `Docs/researches/groups/group-005174-7b5d3f01ecf3_research.md`

## `sources/llvm-project/clang/test/CodeGen/PowerPC/ppc-pmmintrin.c`
This file validates `<pmmintrin.h>` SSE3-on-PPC lowering. `test_pmmintrin` covers addsub, horizontal add/sub, `_mm_lddqu_si128`, duplicated loads, and move-dup shuffles, checking that header implementations map to Altivec/VSX operations such as `vec_merge*`, `vec_add/sub`, `vec_vsx_ld`, and `_mm_shuffle_pd`. The main risk is endian-sensitive shuffle/merge behavior hidden behind simple SSE3 APIs.

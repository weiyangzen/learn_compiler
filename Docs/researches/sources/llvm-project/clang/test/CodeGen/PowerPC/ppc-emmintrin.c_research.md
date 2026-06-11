# Research: sources/llvm-project/clang/test/CodeGen/PowerPC/ppc-emmintrin.c

Source group: `group-005174-7b5d3f01ecf3`
Grouped report: `Docs/researches/groups/group-005174-7b5d3f01ecf3_research.md`

## `sources/llvm-project/clang/test/CodeGen/PowerPC/ppc-emmintrin.c`
This is a very large header-lowering harness for `<emmintrin.h>` on PPC8/P10, BE/LE, Linux and AIX. The many `test_*` functions cover SSE2 arithmetic, compares, conversions, loads/stores, logic, shuffles, masks, fences, streams, and undefined values, while global constants like `_mm_movemask_pd.__perm_mask` and the shuffle selector tables pin endian-specific header implementation details. Integration is through Altivec/VSX intrinsics, inline asm, and PPC-specific helper builtins; the main risk is high maintenance from endian/CPU-sensitive IR exactness.

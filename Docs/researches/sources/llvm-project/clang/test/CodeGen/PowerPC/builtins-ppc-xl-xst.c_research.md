# Research: sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-xl-xst.c

Source group: `group-005173-5b0fd9b8c53e`
Grouped report: `Docs/researches/groups/group-005173-5b0fd9b8c53e_research.md`

## `sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-xl-xst.c`
- Purpose: verifies XL-compatible `vec_xl`/`vec_xst` lowering for multiple vector element types, mostly as plain unaligned byte-offset loads/stores in IR.
- Important symbols: `test1` through `test8` cover `short`, `int`, `long long`, `float`, and `double`; `test9` and `test10` add `vector signed/unsigned __int128` behind `__POWER8_VECTOR__`.
- Dependencies/config: uses `altivec.h`; runs on generic VSX and separately on little-endian Power8 with `CHECK-P8`; checks mostly expect `getelementptr i8` plus `load/store` with `align 1`, rather than target intrinsics.
- Integration role: confirms Clang’s builtin surface for XL compatibility accepts typed pointers and constant byte offsets while producing stable IR across signed/unsigned vector variants.
- Risks/study notes: these tests are intentionally repetitive because type coverage matters; the main thing to notice is that codegen is type-preserving in vector width but operationally just byte-addressed memory traffic.

# Research: sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-xlcompat.c

Source group: `group-005174-7b5d3f01ecf3`
Grouped report: `Docs/researches/groups/group-005174-7b5d3f01ecf3_research.md`

## `sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-xlcompat.c`
This is a PowerPC codegen regression test for XL-compat Altivec behavior, toggling `__XL_COMPAT_ALTIVEC__` and comparing IR against `NOCOMPAT`. The important coverage is `vec_ctf`, `vec_cts`, `vec_ctu`, and `vec_round`, which switch between VSX intrinsics like `llvm.ppc.vsx.xvcvsxdsp`/`xvcvuxdsp` and generic FP conversions, plus XL-style rounding via `readflm`/`setrnd`/`setflm` instead of `llvm.round`. It depends on `<altivec.h>`, `+isa-v207-instructions`, `+power8-vector`, and Power7/8 triples; the main risk is macro-sensitive divergence in result shape and rounding semantics.

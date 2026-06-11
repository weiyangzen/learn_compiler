# Research: sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-vsx.c

Source group: `group-005173-5b0fd9b8c53e`
Grouped report: `Docs/researches/groups/group-005173-5b0fd9b8c53e_research.md`

## `sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-vsx.c`
- Purpose: exhaustive CodeGen regression test for Clang’s PowerPC VSX/Altivec builtin lowering on both `powerpc64` and `powerpc64le`, using `FileCheck` to pin exact LLVM IR patterns.
- Important symbols: `test1()` is the main coverage bucket; globals provide every relevant vector/scalar shape; helper regressions include `xxpermdi_should_not_assert`, `xxsldwi_should_not_assert`, `test_vector_cpsgn_*`, `test_builtin_xvcpsgn*`, `test_recipdivd`, `test_rsqrtd`, and `test_p8overloads_backwards_compat`.
- Dependencies/config: requires `altivec.h`, `+altivec`, `+vsx`, `-flax-vector-conversions=none`, and explicit big-endian vs little-endian `CHECK`/`CHECK-LE` expectations; many checks target LLVM intrinsics such as `llvm.ppc.vsx.*`, `llvm.ppc.altivec.*`, math intrinsics, and raw IR ops like `bitcast`, `shufflevector`, `fneg`, `and/or/xor`.
- Integration role: validates semantic mapping for arithmetic, comparisons, predicates, permutes, loads/stores, endian-aware forms, conversions, splats, fused ops, shifts, reversals, and legacy overload compatibility; this is a front-end-to-IR contract test, not an execution test.
- Risks/study notes: very brittle by design because it checks exact lowering shapes; useful study anchors are the endian-sensitive permute/reverse cases, the many float/integer reinterpretation paths, and the “should_not_assert” regressions that guard against type-mismatch ICEs during shuffle-based lowering.

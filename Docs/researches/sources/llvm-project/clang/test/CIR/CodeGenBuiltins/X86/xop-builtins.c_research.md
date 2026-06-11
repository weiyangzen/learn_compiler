# Research: sources/llvm-project/clang/test/CIR/CodeGenBuiltins/X86/xop-builtins.c

Source group: `group-005068-178579f3fa81`
Grouped report: `Docs/researches/groups/group-005068-178579f3fa81_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGenBuiltins/X86/xop-builtins.c`
- Purpose: regression test for XOP builtin lowering across `emit-cir`, CIR-to-LLVM, and direct old codegen (`OGCG`) on `x86_64-apple-darwin` with `+xop`; it runs in both C/C++ and with/without `-fno-signed-char`.
- Important symbols: `_mm_roti_epi{8,16,32,64}` are expected to lower to `cir.vec.splat` + `cir.call_llvm_intrinsic "fshl"` / `llvm.fshl.*`; `_mm_com_epi*` and `_mm_com_epu*` validate signed vs unsigned `cir.vec.cmp` forms and sign-extension of compare masks back into vector integer lanes; immediates `6` and `7` test constant false/all-true paths.
- Dependencies/integration/risk/study notes: depends on `<x86intrin.h>` builtin definitions and stable mapping from XOP compare immediates to predicates; this file is a CIR parity test against existing Clang behavior, and the main risk is predicate/immediate decoding drift, signedness mishandling, or mask materialization differences between CIR and OGCG.

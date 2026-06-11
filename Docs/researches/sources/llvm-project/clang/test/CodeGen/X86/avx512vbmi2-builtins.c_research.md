# Research: sources/llvm-project/clang/test/CodeGen/X86/avx512vbmi2-builtins.c

Source group: `group-005728-feb3b24f3f9e`
Grouped report: `Docs/researches/groups/group-005728-feb3b24f3f9e_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/avx512vbmi2-builtins.c`
- Purpose: broad regression suite for AVX-512 VBMI2 builtins covering compress/expand, masked loads/stores, fixed-immediate double-shift intrinsics, and variable-count double-shift intrinsics.
- Configuration: `+avx512vbmi2`; C/C++, 32/64-bit Darwin, old/new constant interpreters.
- Important symbols: compress/expand intrinsics for `epi16` and `epi8`; `compressstoreu` / `expandloadu`; fixed-count `_shldi_` / `_shrdi_` families lowering to `llvm.fshl` / `llvm.fshr` with splat immediates; variable-count `_shldv_` / `_shrdv_` families lowering to vector `llvm.fshl` / `llvm.fshr`.
- Dependencies: `<immintrin.h>` and `builtin_test_helpers.h`; masks span `__mmask8`, `__mmask16`, `__mmask32`, `__mmask64`.
- Integration role: this is a high-value ABI/codegen test because it checks both x86-specific intrinsics (`llvm.x86.avx512.mask.compress/expand...`) and generic LLVM funnel-shift intrinsics used by header builtins.
- Risks: the file is dense and easy to regress by changing one immediate or expected lane result. Codegen wrappers and constexpr calls often use different immediates, so a reader must not assume the numeric examples correspond to the wrapper’s `CHECK` value.
- Study notes: split the file mentally into four blocks: compress/expand, fixed-immediate shifts, variable shifts, then masked vs maskz semantics. The fixed-immediate tests are especially useful for understanding when Clang lowers to generic IR instead of an x86-named intrinsic.

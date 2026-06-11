# Research: sources/llvm-project/clang/test/CodeGen/X86/avxifma-builtins.c

Source group: `group-005732-0f2d815daa38`
Grouped report: `Docs/researches/groups/group-005732-0f2d815daa38_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/avxifma-builtins.c`
Purpose: CodeGen and `constexpr` coverage for AVX-IFMA 52-bit multiply-add intrinsics in 128/256-bit forms, including `_avx_` aliases.  
Key symbols/config: wrappers for `_mm{,256}_madd52{hi,lo}_epu64` and `_mm{,256}_madd52{hi,lo}_avx_epu64`; many `TEST_CONSTEXPR` cases target high-half vs low-half accumulation and 52-bit masking behavior.  
Dependencies/integration: `<immintrin.h>` and `builtin_test_helpers.h`; checks lowering to `llvm.x86.avx512.vpmadd52{h,l}.uq.{128,256}` despite AVX branding.  
Risks/study notes: the tests encode subtle semantic facts: only low 52 bits participate, hi/lo accumulate into the destination, and the `_avx_` names are aliases to the same backend intrinsics.

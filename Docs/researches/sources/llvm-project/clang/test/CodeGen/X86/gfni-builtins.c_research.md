# Research: sources/llvm-project/clang/test/CodeGen/X86/gfni-builtins.c

Source group: `group-005733-7a1efc6e7e6b`
Grouped report: `Docs/researches/groups/group-005733-7a1efc6e7e6b_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/gfni-builtins.c`
Provides broad GFNI coverage across SSE, AVX, AVX512F/VL, and AVX512BW/VL, including lowering and many constexpr result tables. Key builtin families are `_gf2p8affineinv_epi64_epi8`, `_gf2p8affine_epi64_epi8`, and `_gf2p8mul_epi8` in 128/256/512-bit forms plus masked/maskz AVX512 variants; dependencies are `<immintrin.h>`, `builtin_test_helpers.h`, and LLVM `llvm.x86.vgf2p8*` intrinsics.

This integrates header definitions, feature gating (`__AVX__`, `__AVX512F__`, `__AVX512BW__`), masked select semantics, and constant evaluation. Main risks are verbosity and brittleness of hard-coded output vectors, but as a study reference it is valuable because it shows both unmasked lowering and how AVX512 mask builtins become explicit `select` over vector results.

# Research: sources/llvm-project/clang/lib/Headers/avx10_2_512bf16intrin.h

Source group: `group-004923-a439862836f4`
Grouped report: `Docs/researches/groups/group-004923-a439862836f4_research.md`

## `sources/llvm-project/clang/lib/Headers/avx10_2_512bf16intrin.h`
- Purpose: large AVX10.2 BF16 vector API for constructors, casts, loads/stores, arithmetic, comparisons, classification, scaling, reciprocal/sqrt helpers, and fused multiply-add families on 512-bit BF16 vectors.
- Symbols/configuration: requires inclusion through `<immintrin.h>` and `__SSE2__`; defines unaligned storage type `__m512bh_u`, `__DEFAULT_FN_ATTRS512` with `target("avx10.2")` and 512-bit minimum width, plus an optional `constexpr` variant in C++11+.
- Dependencies/integration: depends on surrounding x86 intrinsic types/functions like `__m128bh`, `__m256bh`, `_mm512_setzero_ps`, `_mm512_setzero_si512`, and mask-selection builtins; it is a high-level wrapper layer over AVX10 BF16 builtins and generic vector arithmetic.
- Risks/study notes: many operations are pure type-punning/vector expressions, so ABI layout of BF16 vector types is central; masked FMA helpers use unusual parameter ordering/pass-through conventions that are worth checking against Intel intrinsic naming rather than assuming the float versions’ signatures.

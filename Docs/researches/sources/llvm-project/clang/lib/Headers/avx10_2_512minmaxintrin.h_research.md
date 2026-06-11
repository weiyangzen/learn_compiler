# Research: sources/llvm-project/clang/lib/Headers/avx10_2_512minmaxintrin.h

Source group: `group-004923-a439862836f4`
Grouped report: `Docs/researches/groups/group-004923-a439862836f4_research.md`

## `sources/llvm-project/clang/lib/Headers/avx10_2_512minmaxintrin.h`
- Purpose: AVX10.2 min/max-with-control-immediate macros for BF16, FP16, FP32, and FP64 512-bit vectors, including masked and rounding forms.
- Symbols/configuration: macro-only surface; no local target attribute wrapper is introduced here, so correctness depends on inclusion context and builtin availability.
- Dependencies/integration: relies on builtins like `__builtin_ia32_vminmax*512_round_mask` and existing zero/undefined helpers from the surrounding AVX-512/AVX10 headers.
- Risks/study notes: the BF16 macro `_mm512_minmax_pbh(A, B, C)` visibly passes `A` twice to `__builtin_ia32_vminmaxbf16512`, ignoring `B`; that is a concrete source-visible risk and the first thing to verify if behavior looks wrong.

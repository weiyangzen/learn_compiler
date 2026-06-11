# Research: sources/llvm-project/clang/lib/Headers/avxneconvertintrin.h

Source group: `group-004931-e2aeb08934c0`
Grouped report: `Docs/researches/groups/group-004931-e2aeb08934c0_research.md`

## `sources/llvm-project/clang/lib/Headers/avxneconvertintrin.h`

- Purpose: exposes AVXNECONVERT conversion/broadcast intrinsics for BF16 and FP16 data, mainly converting to packed FP32 or narrowing FP32 to BF16.
- Important symbols/configuration: guarded by `__IMMINTRIN_H`, `__SSE2__`, and its own include guard; defines `__DEFAULT_FN_ATTRS128/256` with `__target__("avxneconvert")`. Public entry points are `_mm*_bcstnebf16_ps`, `_mm*_bcstnesh_ps`, `_mm*_cvtnee*`, `_mm*_cvtneo*`, and `_mm*_cvtneps_avx_pbh`.
- Dependencies: depends on BF16/FP16 vector types already declared elsewhere (`__m128bh`, `__m256bh`, `__m128h`, `__m256h`, `__bf16`, `_Float16`) and on AVXNECONVERT-specific Clang builtins such as `__builtin_ia32_vbcstnebf162ps*` and `__builtin_ia32_vcvtne*`.
- Integration role: thin instruction wrappers only; each function is a direct builtin call with no extra algorithmic logic. The header covers three patterns: scalar memory broadcast to FP32 vectors, even/odd-lane unpack-and-convert from packed BF16/FP16 memory, and FP32-to-BF16 narrowing.
- Risks and study notes: precision loss is inherent in BF16 narrowing; even/odd conversion APIs are easy to misuse because lane selection is encoded in the intrinsic name, not a parameter; all source operands are memory pointers for the unpack/broadcast forms shown here, so aliasing/alignment expectations come from the pointed-to type. This file is useful as a compact example of “new ISA header = target attrs + direct builtin wrappers + rich operation comments.”

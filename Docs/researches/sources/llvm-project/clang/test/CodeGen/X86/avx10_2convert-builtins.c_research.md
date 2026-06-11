# Research: sources/llvm-project/clang/test/CodeGen/X86/avx10_2convert-builtins.c

Source group: `group-005724-6e4ed013df16`
Grouped report: `Docs/researches/groups/group-005724-6e4ed013df16_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/avx10_2convert-builtins.c`
- Purpose: CodeGen tests for AVX10.2 low-precision conversion builtins involving FP32/FP16 plus BF8/HF8 and “bias”/signed variants, across 128-bit and 256-bit forms.
- Important symbols:
  - FP32 to FP16 pair-pack: `_mm*_cvtx2ps_ph` -> `@llvm.x86.avx10.mask.vcvt2ps2phx.{128,256}`.
  - Bias-based conversions: `_mm*_cvtbiasph_bf8/hf8`, `_mm*_cvts_biasph_bf8/hf8` -> `vcvtbiasph2*`.
  - Pairwise FP16 to BF8/HF8: `_mm*_cvt2ph_bf8/hf8`, `_mm*_cvts_2ph_bf8/hf8` -> `vcvt2ph2*`.
  - Reverse conversions: `_mm*_cvthf8_ph`, `_mm*_cvtph_bf8/hf8`, `_mm*_cvts_ph_bf8/hf8`.
  - BF8 to FP16 fallback: `_mm*_cvtbf8_ph` uses sign-extension plus `pslli.w`, not a dedicated AVX10 intrinsic.
- Configuration/deps: `-ffreestanding`, `-flax-vector-conversions=none`, `-target-feature +avx10.2`, both `x86_64` and `i386`, `-Werror`; depends on `<immintrin.h>`.
- Integration role: validates new low-precision frontend builtin APIs and the exact backend entry point names selected for each packed conversion family.
- Risks: mask semantics are only explicitly checked for some forms via `select`; immediate/rounding behavior is not exercised. The BF8-to-half lowering is implementation-shaped and could be brittle if Clang later uses a different IR expansion.
- Study notes: return/storage types make packing explicit: many BF8/HF8 conversions return integer vectors (`__m128i`/`__m256i`) because the 8-bit float encodings are transported as bytes, not native LLVM FP element types.

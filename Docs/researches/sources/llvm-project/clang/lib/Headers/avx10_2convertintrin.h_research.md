# Research: sources/llvm-project/clang/lib/Headers/avx10_2convertintrin.h

Source group: `group-004924-88889dfc07d9`
Grouped report: `Docs/researches/groups/group-004924-88889dfc07d9_research.md`

## `sources/llvm-project/clang/lib/Headers/avx10_2convertintrin.h`
Purpose: AVX10.2 conversion intrinsics spanning FP32<->FP16, FP16<->FP8 (`bf8` E5M2 and `hf8` E4M3), bias-assisted FP8 conversion, and saturating/non-saturating variants for 128-bit and 256-bit vectors.

Important symbols/configuration:
- Gated by `__IMMINTRIN_H` and `__SSE2__`, with `__DEFAULT_FN_ATTRS128/256`.
- Large family naming scheme: `cvt*` for conversion, `cvts*` for saturating conversion, `mask`/`maskz` forms for merge/zero behavior.
- Most operations map directly to `__builtin_ia32_vcvt*` builtins; notable exception: BF8-to-FP16 uses compositional emulation with `_mm_cvtepi8_epi16` + shift.

Dependencies/integration:
- Depends on half and FP8-related vector typedefs already exposed through `<immintrin.h>` (`__m128h`, `__m256h`, `__m128i`, masks, zero/undefined helpers).
- Serves as Clang’s user-facing wrapper layer for new AVX10.2 conversion instructions and a few non-single-instruction convenience intrinsics.

Risks:
- Very large API surface increases risk of copy/paste drift; visible comments/signatures already show formatting inconsistencies and some doc typos.
- Bias-based FP8 conversions return packed integer vectors; callers must know lane packing and that many 256-bit inputs still produce 128-bit FP8 outputs.
- The “does not correspond to a single instruction” BF8-to-FP16 helpers encode format assumptions by sign/zero extension and shifting; they are less obviously ISA-backed than the builtin-based wrappers.

Study notes:
- Read in clusters: FP32->FP16, bias-assisted FP16->FP8, pairwise FP16->FP8, FP8->FP16, single-source FP16->FP8, then BF8 exact expansion helpers.
- Comments are unusually rich and spell out per-lane dataflow; they are the best guide to packing order and mask behavior.

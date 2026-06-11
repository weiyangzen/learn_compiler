# Research: sources/llvm-project/clang/lib/Headers/avx10_2satcvtdsintrin.h

Source group: `group-004924-88889dfc07d9`
Grouped report: `Docs/researches/groups/group-004924-88889dfc07d9_research.md`

## `sources/llvm-project/clang/lib/Headers/avx10_2satcvtdsintrin.h`
Purpose: AVX10.2 saturating/truncating floating-point-to-integer conversions, covering scalar rounded truncation macros and packed conversions from `ps`/`pd` to signed/unsigned 32-bit and 64-bit integers.

Important symbols/configuration:
- Attribute macros for 128/256-bit AVX10.2 functions.
- Scalar macros `_mm_cvtts_round*_*` directly call builtins for truncating conversion with explicit rounding control.
- Packed families: `_mm*_cvtts_{pd,ps}_{epi32,epu32,epi64,epu64}` plus mask/maskz forms.

Dependencies/integration:
- Depends on standard SIMD types, `_mm_undefined_*`, `_mm_setzero_*`, and x86 builtins such as `__builtin_ia32_vcvttps2qqs256_mask`.
- This is the compiler header layer exposing packed saturating/truncating conversion instructions to user code.

Risks:
- Several visible type inconsistencies merit scrutiny: e.g. `_mm_cvtts_roundsd_i32` casts through `__m128` while sibling macros use `__m128d`; `_mm_maskz_cvtts_pd_epi32` uses `__mmask16` while neighboring APIs use `__mmask8`.
- Some 256-bit “ps to epi64/epu64” APIs take `__m128` inputs, implying 4 float inputs widened to 4 qword outputs; that may be correct ISA packing, but it is easy to misread.
- Because these are saturating/truncating conversions, semantic edge cases around NaN, overflow, and signedness are entirely delegated to the underlying builtins.

Study notes:
- Separate scalar macros from packed vector wrappers when reading; they solve related but different API problems.
- The result width often shrinks or changes lane count, so always track destination element count rather than source vector width alone.

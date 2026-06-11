# Research: sources/llvm-project/clang/lib/Headers/sm4evexintrin.h

Source group: `group-004940-4438ea1fe7f5`
Grouped report: `Docs/researches/groups/group-004940-4438ea1fe7f5_research.md`

## `sources/llvm-project/clang/lib/Headers/sm4evexintrin.h`
Purpose: exposes 512-bit EVEX/AVX10.2 SM4 intrinsics.

Important symbols/configuration:
- Must come through `<immintrin.h>`.
- `__DEFAULT_FN_ATTRS512` uses `target("sm4,avx10.2")` and `__min_vector_width__(512)`.
- Exports `_mm512_sm4key4_epi32` and `_mm512_sm4rnds4_epi32`.

Dependencies:
- Builtins `__builtin_ia32_vsm4key4512` and `vsm4rnds4512`.

Integration role:
- Extends the SM4 intrinsic family to 512-bit vectors with AVX10.2/EVEX-specific lowering.

Risks:
- Hard target requirement combines two features (`sm4,avx10.2`), so build configuration must match.
- No explanatory pseudocode here, unlike the 128/256-bit SM4 header.

Study notes:
- This file is intentionally minimal because the semantics mirror the narrower-width SM4 forms.

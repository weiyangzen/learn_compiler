# Research: sources/llvm-project/clang/lib/Headers/avx10_2minmaxintrin.h

Source group: `group-004924-88889dfc07d9`
Grouped report: `Docs/researches/groups/group-004924-88889dfc07d9_research.md`

## `sources/llvm-project/clang/lib/Headers/avx10_2minmaxintrin.h`
Purpose: macro-only AVX10.2 min/max selection intrinsics for BF16, FP16, FP32, FP64, and scalar lane forms with optional masks and rounding control.

Important symbols/configuration:
- Exposes `_mm*_minmax_*` families plus masked and zero-masked variants.
- Vector forms call `__builtin_ia32_vminmax*` builtins directly.
- Scalar `sd/sh/ss` forms also expose `_round_` variants and use `_MM_FROUND_CUR_DIRECTION`.

Dependencies/integration:
- Depends on prior type definitions and zero/undefined helpers from `<immintrin.h>`.
- Integrates as preprocessor macros rather than inline functions, so arguments may be evaluated multiple times only insofar as nested macro expansion permits; builtin calls still happen in one expression.

Risks:
- Macro form weakens type/debug ergonomics relative to inline functions.
- There are visible mask-width inconsistencies, e.g. `_mm_mask_minmax_ph` passes `(__mmask16)-1` for a 128-bit FP16 mask path where neighboring APIs use `__mmask8`; that is worth validating during codegen/tests.
- Zeroing BF16 variants use `__builtin_bit_cast` from zeroed FP32 vectors, which is correct as a bit pattern but less explicit than dedicated BF16 zero helpers.

Study notes:
- The file’s key semantic parameter is the integer control operand `C`, which selects the min/max behavior variant.
- Scalar forms differ from packed forms by honoring explicit rounding-control inputs.

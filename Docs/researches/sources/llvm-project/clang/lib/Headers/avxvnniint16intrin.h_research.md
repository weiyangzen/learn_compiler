# Research: sources/llvm-project/clang/lib/Headers/avxvnniint16intrin.h

Source group: `group-004931-e2aeb08934c0`
Grouped report: `Docs/researches/groups/group-004931-e2aeb08934c0_research.md`

## `sources/llvm-project/clang/lib/Headers/avxvnniint16intrin.h`

- Purpose: defines AVX VNNI INT16 dot-product intrinsics that multiply adjacent 16-bit pairs, reduce within each group, and accumulate into 32-bit lanes.
- Important symbols/configuration: all APIs are macros, not inline functions. Families are `_mm/_mm256_dpwsud_epi32`, `_dpwsuds_`, `_dpwusd_`, `_dpwusds_`, `_dpwuud_`, and `_dpwuuds_`, covering signed/unsigned operand combinations and saturating vs non-saturating accumulation.
- Dependencies: requires `<immintrin.h>` and existing vector types (`__m128i`, `__m256i`, `__v4si`, `__v8si`, `__v8hi`, `__v16hi`, `__v8hu`, `__v16hu`). Every macro lowers directly to a Clang builtin like `__builtin_ia32_vpdpwsud128/256`.
- Integration role: provides the user-visible spelling for VNNI INT16 instructions used in quantized / mixed-precision accumulation code. Because these are macros, operand types and immediate-free semantics are handed almost entirely to builtin lowering.
- Risks and study notes: mnemonic similarity is a real maintenance hazard because sign semantics are encoded in only a few letters (`s/u` ordering matters), and saturation behavior differs between `...S` and non-`...S` forms. Unlike `avxintrin.h`, this file does not add local `__target__` attribute wrappers. The visible comments also show minor documentation drift: repeated text blocks and at least one code-signature typo around `_mm256_dpwusds_epi32`, so the macro definitions are more trustworthy than nearby prose.

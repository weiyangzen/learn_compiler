# Research: sources/llvm-project/clang/lib/Headers/avx10_2niintrin.h

Source group: `group-004924-88889dfc07d9`
Grouped report: `Docs/researches/groups/group-004924-88889dfc07d9_research.md`

## `sources/llvm-project/clang/lib/Headers/avx10_2niintrin.h`
Purpose: AVX10.2 “new instruction” wrappers, mainly masked forms for FP16 VNNI dot-product (`dpph`), masked `mpsadbw`, and masked INT8/INT16 VNNI dot-product accumulators.

Important symbols/configuration:
- `__DEFAULT_FN_ATTRS128/256` target `avx10.2`.
- FP16 VNNI surface: `_mm_dpph_ps`, `_mm256_dpph_ps` plus mask/maskz forms.
- INT8/INT16 VNNI surface: masked wrappers around existing `_mm*_dpb*` and `_mm*_dpw*` operations using `__builtin_ia32_selectd_*`.

Dependencies/integration:
- Depends on earlier intrinsic families already providing the unmasked base ops such as `_mm_dpbssd_epi32`, `_mm256_dpwuud_epi32`, `_mm_mpsadbw_epu8`.
- This header’s role is mostly “masked AVX10.2 exposure” rather than defining the arithmetic itself.

Risks:
- The masked wrappers inherit all semantics from the base intrinsics, so correctness depends on those upstream definitions.
- Some mask widths are narrower than vector element counts because masking is on destination dword lanes (`__mmask8` for 128/256-bit dword results), which can be non-obvious for users expecting byte/word masks.
- `_mm_maskz_dpph_ps` and `_mm256_maskz_dpph_ps` take an unused passthrough-like `__W` parameter in the signature even though zero-masked results ignore it; this is visible API oddity.

Study notes:
- The design pattern is consistent: compute base intrinsic, then merge with passthrough or zero using `select*` builtins.
- Group the file mentally into FP16 dot-product, byte SAD masking, INT8 VNNI, and INT16 VNNI sections.

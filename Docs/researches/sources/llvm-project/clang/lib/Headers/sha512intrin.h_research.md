# Research: sources/llvm-project/clang/lib/Headers/sha512intrin.h

Source group: `group-004940-4438ea1fe7f5`
Grouped report: `Docs/researches/groups/group-004940-4438ea1fe7f5_research.md`

## `sources/llvm-project/clang/lib/Headers/sha512intrin.h`
Purpose: exposes AVX/EVEX-style SHA-512 vector intrinsics for message scheduling and rounds.

Important symbols/configuration:
- Must come through `<immintrin.h>`.
- `__DEFAULT_FN_ATTRS256` uses `target("sha512")` and `__min_vector_width__(256)`.
- Exports `_mm256_sha512msg1_epi64`, `_mm256_sha512msg2_epi64`, `_mm256_sha512rnds2_epi64`.

Dependencies:
- Builtins `__builtin_ia32_vsha512msg1`, `vsha512msg2`, `vsha512rnds2`.
- Uses vector types `__m256i`, `__m128i`, `__v4du`, `__v2du`.

Integration role:
- High-level intrinsic names plus extensive pseudocode documentation mapping vector lanes to SHA-512 schedule/state evolution.

Risks:
- Mixed operand widths (`__m256i` plus `__m128i`) require careful lane interpretation.
- Comments imply strict lane ordering assumptions; misuse is easy if caller state packing differs.

Study notes:
- The pseudocode is the real value here; the implementation wrappers are trivial.
- `rnds2` updates only part of the state, matching Intel’s split-state SHA intrinsic style.

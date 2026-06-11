# Research: sources/llvm-project/clang/lib/Headers/avx512vlbitalgintrin.h

Source group: `group-004927-167153496da5`
Grouped report: `Docs/researches/groups/group-004927-167153496da5_research.md`

## `sources/llvm-project/clang/lib/Headers/avx512vlbitalgintrin.h`
- Purpose: VL AVX-512 BITALG wrappers for vector popcount and bit-shuffle mask generation on 128-bit/256-bit vectors.
- Important symbols/config: `__DEFAULT_FN_ATTRS128/256` target `avx512vl,avx512bitalg`; defines `_mm{,256}_popcnt_epi8/epi16` with merge/zero masks, plus `_mm{,256}_bitshuffle_epi64_mask` and masked variants.
- Dependencies: uses `__builtin_elementwise_popcount`, `selectb_*`, `selectw_*`, and `__builtin_ia32_vpshufbitqmb128/256_mask`; requires lane masks sized to result granularity.
- Integration role: offers a clean frontend for per-byte/per-word population counts and for producing predicate masks from bit-shuffle patterns, both common in packed-bit and text-processing code.
- Risks: popcount returns vector integers, while bitshuffle returns masks, so result type changes materially across APIs; signedness of input vectors is irrelevant for popcount but lane width is not.
- Study notes: this header is straightforward; the only nontrivial point is that bitshuffle does not return shuffled data, it returns a mask register derived from the shuffle test.

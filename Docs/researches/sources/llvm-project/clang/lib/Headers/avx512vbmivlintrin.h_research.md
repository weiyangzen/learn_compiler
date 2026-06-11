# Research: sources/llvm-project/clang/lib/Headers/avx512vbmivlintrin.h

Source group: `group-004927-167153496da5`
Grouped report: `Docs/researches/groups/group-004927-167153496da5_research.md`

## `sources/llvm-project/clang/lib/Headers/avx512vbmivlintrin.h`
- Purpose: VL companion for VBMI, bringing 128-bit and 256-bit byte-permute/multishift intrinsics.
- Important symbols/config: `__DEFAULT_FN_ATTRS128/256` target `avx512vbmi,avx512vl`; defines `_mm{,256}_permutex2var_epi8`, `_mask`, `_mask2`, `_maskz`, `_permutexvar_epi8`, and `_multishift_epi64_epi8`.
- Dependencies: uses the 128/256 variants of `vpermi2varqi`, `permvarqi`, `vpmultishiftqb`, and byte-select builtins; mask widths scale with byte count (`__mmask16`/`__mmask32`).
- Integration role: same semantics as the 512-bit header, but usable in codepaths that prefer narrower vectors or need AVX-512VL compatibility.
- Risks: `_mask2_` fallback semantics again differ from normal `_mask_`; because these are byte-indexed operations, signed/unsigned lane interpretation is irrelevant but byte ordering assumptions are not.
- Study notes: best read in parallel with `avx512vbmiintrin.h`; the file is mostly mechanical width adaptation.

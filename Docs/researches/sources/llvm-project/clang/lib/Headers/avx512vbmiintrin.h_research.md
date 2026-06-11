# Research: sources/llvm-project/clang/lib/Headers/avx512vbmiintrin.h

Source group: `group-004927-167153496da5`
Grouped report: `Docs/researches/groups/group-004927-167153496da5_research.md`

## `sources/llvm-project/clang/lib/Headers/avx512vbmiintrin.h`
- Purpose: exposes 512-bit AVX-512 VBMI byte-permutation and multishift primitives.
- Important symbols/config: `__DEFAULT_FN_ATTRS` targets `avx512vbmi`; defines `_mm512_permutex2var_epi8`, `_mm512_permutexvar_epi8`, `_mm512_multishift_epi64_epi8`, and their merge/zero/mask2 variants.
- Dependencies: depends on `__builtin_ia32_vpermi2varqi512`, `permvarqi512`, `vpmultishiftqb512`, and `selectb_512`; uses `__mmask64` because all operations are byte-lane addressed.
- Integration role: byte-granularity permutation is a core SIMD substrate for lookup-table style transforms, text/bitstream processing, and vectorized rearrangement where earlier AVX-512 permutes were too coarse.
- Risks: `_mask2_` variants use the index vector as the fallback destination, which is easy to miss; mask width is 64, so mistakes in mask construction can silently affect only subsets of bytes.
- Study notes: the entire header is a thin naming shim; the important conceptual split is “choose from A/B by index” versus “extract byte windows from 64-bit lanes.”

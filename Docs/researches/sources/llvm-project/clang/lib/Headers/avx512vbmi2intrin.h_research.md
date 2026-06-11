# Research: sources/llvm-project/clang/lib/Headers/avx512vbmi2intrin.h

Source group: `group-004927-167153496da5`
Grouped report: `Docs/researches/groups/group-004927-167153496da5_research.md`

## `sources/llvm-project/clang/lib/Headers/avx512vbmi2intrin.h`
- Purpose: exposes AVX-512 VBMI2 byte/word compress-expand and bit-shift-double intrinsics for 512-bit integer vectors.
- Important symbols/config: `__DEFAULT_FN_ATTRS` targets `avx512vbmi2`; visible APIs cover `_mm512_mask{,z}_compress_epi{8,16}`, `compressstoreu`, `_mm512_mask{,z}_expand_epi{8,16}`, `expandloadu`, immediate `shldi/shrdi`, and variable `shldv/shrdv`.
- Dependencies: built on `__builtin_ia32_compress*`, `expand*`, `compressstore*`, `expandload*`, `vpshld*`, `vpshrd*`, `__builtin_elementwise_fshl/fshr`, and mask-select builtins for byte/word/dword/qword lanes.
- Integration role: provides frontend names for dense packing/unpacking and cross-register bit shifts, which are useful for parsing, codecs, bit-sliced data paths, and vectorized packing logic.
- Risks: immediate and variable shift families have different lowering paths; `shrdv` explicitly swaps operands before `fshr`, which is easy to misuse if one assumes source order matches the intrinsic name; compress/expand memory forms are unaligned-by-construction.
- Study notes: this header shows two implementation styles side by side: direct instruction builtins for compress/expand and generic elementwise funnel shifts for variable shifts.

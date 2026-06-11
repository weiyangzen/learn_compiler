# Research: sources/llvm-project/clang/test/CIR/CodeGenBuiltins/X86/avx512vp2intersect-builtins.c

Source group: `group-005067-69c6cf79f07d`
Grouped report: `Docs/researches/groups/group-005067-69c6cf79f07d_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGenBuiltins/X86/avx512vp2intersect-builtins.c`
- Purpose: same VP2INTERSECT coverage as the VL file, but for full-width AVX512 512-bit operations.
- Key symbols/config: requires `+avx512vp2intersect`; tests `_mm512_2intersect_epi32` and `_mm512_2intersect_epi64`. Result records are two mask vectors, then bitcast/stored to `__mmask16` or `__mmask8`.
- Integration/risk/study notes: compared with the VL file, no shuffle padding is needed because the result lane counts already match mask widths. This file is a cleaner reference for the intended intrinsic ABI before the extra packing logic in smaller-vector variants.

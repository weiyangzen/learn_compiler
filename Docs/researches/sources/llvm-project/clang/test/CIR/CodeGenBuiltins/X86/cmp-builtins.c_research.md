# Research: sources/llvm-project/clang/test/CIR/CodeGenBuiltins/X86/cmp-builtins.c

Source group: `group-005067-69c6cf79f07d`
Grouped report: `Docs/researches/groups/group-005067-69c6cf79f07d_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGenBuiltins/X86/cmp-builtins.c`
- Purpose: broad AVX512BW/VL compare-mask lowering coverage for signed and unsigned integer element widths 8/16/32/64 across 128/256/512-bit vectors.
- Key symbols/config: requires `+avx512vl +avx512bw`; exercises `_mm{,256,512}_{mask_}cmp_epi*` and `_mm{,256,512}_{mask_}cmp_epu*` with immediate compare predicates, mostly `0` (equality), plus special constant cases like imm `3` and `7`.
- Integration/risk/study notes: most checks focus on `cir.vec.cmp`, bitcasts between mask integers and `<N x i1>`-style vectors, and shuffle-based widening/narrowing for 32/64-bit lane masks. The biggest study point is mask packing discipline: 4-lane and 2-lane compares are expanded to 8-bit masks via shuffle, then masked variants reverse that packing before `and`.

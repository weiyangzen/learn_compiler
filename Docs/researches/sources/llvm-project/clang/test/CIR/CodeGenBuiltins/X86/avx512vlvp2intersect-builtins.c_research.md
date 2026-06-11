# Research: sources/llvm-project/clang/test/CIR/CodeGenBuiltins/X86/avx512vlvp2intersect-builtins.c

Source group: `group-005067-69c6cf79f07d`
Grouped report: `Docs/researches/groups/group-005067-69c6cf79f07d_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGenBuiltins/X86/avx512vlvp2intersect-builtins.c`
- Purpose: checks VL forms of VP2INTERSECT for 128-bit and 256-bit integer vectors, ensuring mask outputs are extracted and stored correctly through CIR and LLVM.
- Key symbols/config: requires `+avx512vp2intersect +avx512vl`; tests `_mm{,256}_2intersect_epi{32,64}`. CIR declares anonymous record types for the pair of boolean vectors returned by the LLVM intrinsics `llvm.x86.avx512.vp2intersect.{d,q}.{128,256}`.
- Integration/risk/study notes: the interesting part is not the call itself but packing `<N x i1>` results into `__mmask8` storage. For narrower 64-bit element forms, CIR/LLVM use shuffles with zero vectors to widen 2- or 4-lane boolean vectors into 8-bit mask layout, which is an easy place for ABI mismatches.

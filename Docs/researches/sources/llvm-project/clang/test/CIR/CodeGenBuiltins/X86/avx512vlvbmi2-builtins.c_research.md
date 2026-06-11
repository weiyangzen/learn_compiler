# Research: sources/llvm-project/clang/test/CIR/CodeGenBuiltins/X86/avx512vlvbmi2-builtins.c

Source group: `group-005067-69c6cf79f07d`
Grouped report: `Docs/researches/groups/group-005067-69c6cf79f07d_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGenBuiltins/X86/avx512vlvbmi2-builtins.c`
- Purpose: validates AVX512VLVBMI2 masked `compress` and `expand` builtins on 128-bit vectors, including mask-preserving and mask-zeroing variants for `epi8` and `epi16`.
- Key symbols/config: uses `__m128i`, `__mmask8`, `__mmask16`; RUN lines enable `+avx512vlvbmi2` and `-Wsign-conversion`. Core lowerings are `llvm.x86.avx512.mask.compress.*` and `llvm.x86.avx512.mask.expand.*`, with CIR bitcasts from scalar mask integers to `<N x i1>`-like vector masks.
- Integration/risk/study notes: zero-masked forms explicitly synthesize zero vectors before intrinsic calls, so the test also covers frontend expansion logic, not just direct builtin mapping. Main risk area is mask width/element width alignment and bitcast correctness across CIR/LLVM.

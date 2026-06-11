# Research: sources/llvm-project/clang/test/CIR/CodeGenBuiltins/X86/align-builtins.c

Source group: `group-005065-517b6767c829`
Grouped report: `Docs/researches/groups/group-005065-517b6767c829_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGenBuiltins/X86/align-builtins.c`
Purpose: checks x86 AVX-512VL alignment builtins are expressed as vector shuffles rather than opaque target intrinsics.

Important symbols/configuration: runs in both C and C++ with `+avx512vl`; includes `__builtin_ia32_alignd{128,256,512}` and `alignq{128,256,512}`. CIR expects `cir.vec.shuffle`; LLVM/OGCG expect `shufflevector` with identity masks for immediate `0`.

Dependencies/integration role: depends on `<immintrin.h>` vector typedefs and Clang builtin expansion logic. It shows CIR can represent these builtins with target-independent shuffle IR.

Risks/study notes: current cases only use immediate `0`, so they validate canonical lowering shape but not nontrivial lane offsets. Identity-mask expectations make this a good sanity test, not exhaustive coverage.

# Research: sources/llvm-project/clang/test/CIR/CodeGenBuiltins/X86/avx512-reduceMinMaxIntrin.c

Source group: `group-005065-517b6767c829`
Grouped report: `Docs/researches/groups/group-005065-517b6767c829_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGenBuiltins/X86/avx512-reduceMinMaxIntrin.c`
Purpose: similar to the previous file, but for floating min/max reductions and NaN-related fast-math flags.

Important symbols/configuration: `-O0`, `skylake-avx512`; functions `_mm512_reduce_max_pd/ps` and `_mm512_reduce_min_pd/ps`. CIR checks generic `vector.reduce.fmax/fmin`; LLVM/OGCG check `llvm.vector.reduce.fmax/fmin` and presence of `nnan` in OGCG.

Dependencies/integration role: validates that AVX-512 min/max wrappers lower through generic reduction intrinsics while preserving the intended floating semantics.

Risks/study notes: the interesting part is not the call itself but the constrained fast-math contract: the test wants `nnan` in OGCG and avoids accidental duplication around surrounding arithmetic.

# Research: sources/llvm-project/clang/test/OpenMP/target_parallel_for_simd_aligned_messages.cpp

Source group: `group-005934-698c827da398`
Grouped report: `Docs/researches/groups/group-005934-698c827da398_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_parallel_for_simd_aligned_messages.cpp`
Purpose: diagnostics for `aligned(...)` on `target parallel for simd`, emphasizing C++ name lookup, clause argument kinds, alignment constant-expression rules, and template-instantiated values.

Important symbols/configuration: `test_aligned_colons` probes colon parsing vs `::`, static member references (`B::ib`, `B::bfoo`), namespace qualification, and non-power-of-two warnings. `test_template` and `test_warn` drive template-instantiated negative/zero alignment values. `foomain` and `main` cover malformed syntax, non-pointer/non-array arguments, incomplete `S1`, threadprivate `h`, and non-constant alignment expressions through reference `j`.

Dependencies/integration role: front-end diagnostic suite for the SIMD-specific aligned clause on the combined directive, run in C++11 mode for both `-fopenmp` and `-fopenmp-simd`.

Risks/study notes: many expectations depend on C++ parser disambiguation around `:` vs `::`. This file is a good reference for the exact distinction between “expected variable name,” “wrong aligned subject type,” “non-ICE alignment,” and “alignment not power of 2.”

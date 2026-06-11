# Research: sources/llvm-project/clang/test/OpenMP/masked_taskloop_simd_firstprivate_messages.cpp

Source group: `group-005878-ab94ddef3b78`
Grouped report: `Docs/researches/groups/group-005878-ab94ddef3b78_research.md`

## `sources/llvm-project/clang/test/OpenMP/masked_taskloop_simd_firstprivate_messages.cpp`
`firstprivate` sema test for the SIMD-combined directive. It largely mirrors the non-SIMD file but changes the predetermined loop-variable rule from `private` to `linear`, and also accepts SIMD-specific clauses like `safelen`. Integration role is to ensure task + simd data-sharing analysis composes correctly; the most important study point is the diagnostic shift for loop iteration variables under SIMD semantics.

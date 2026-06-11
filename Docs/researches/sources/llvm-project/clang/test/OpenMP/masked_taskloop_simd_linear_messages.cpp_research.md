# Research: sources/llvm-project/clang/test/OpenMP/masked_taskloop_simd_linear_messages.cpp

Source group: `group-005878-ab94ddef3b78`
Grouped report: `Docs/researches/groups/group-005878-ab94ddef3b78_research.md`

## `sources/llvm-project/clang/test/OpenMP/masked_taskloop_simd_linear_messages.cpp`
Comprehensive sema test for the SIMD-only `linear` clause on `masked taskloop simd`, including old vs new OpenMP 5.2 syntax, modifiers `val`/`uval`/`ref`, step parsing, duplicate modifiers/steps, nested-name parsing, pointer/integer type requirements, threadprivate rejection, zero-step warnings, and template-dependent cases. Important symbols are the `OMP52` conditional blocks, `B::ib`, `X::x`, `j` as a reference, and the template helpers that force instantiation-sensitive diagnostics. This is one of the densest clause-specific studies in the set because it captures both syntax migration and semantic restrictions for linear variables.

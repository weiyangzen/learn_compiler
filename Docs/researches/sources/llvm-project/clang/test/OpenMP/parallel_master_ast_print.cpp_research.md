# Research: sources/llvm-project/clang/test/OpenMP/parallel_master_ast_print.cpp

Source group: `group-005898-8b8437db78ed`
Grouped report: `Docs/researches/groups/group-005898-8b8437db78ed_research.md`

## `sources/llvm-project/clang/test/OpenMP/parallel_master_ast_print.cpp`
- Purpose: AST-printer regression test for `#pragma omp parallel master`, including template/member cases, reductions, array sections, `copyin`, `proc_bind`, and PCH round-trips.
- Important symbols: `S1`, template bases `S7<T>`/`S8`, threadprivate template static `S<T>::TS`, `tmain<T,C>`, global `thrp`, and `main`.
- Configuration: `-ast-print` plus `FileCheck`, with both `-fopenmp` and `-fopenmp-simd`, and PCH emit/include.
- Dependencies/integration: exercises AST printing of member-qualified clause items (`this->a`, `this->S7<S1>::a`), reductions on array sections, `if(parallel:)`, `copyin`, `proc_bind`, and specialization-aware threadprivate printing.
- Risks: printer canonicalization is very formatting-sensitive, especially with dependent names and array-section syntax.
- Study notes: this is a good reference for how Clang normalizes member expressions in printed OpenMP clauses.

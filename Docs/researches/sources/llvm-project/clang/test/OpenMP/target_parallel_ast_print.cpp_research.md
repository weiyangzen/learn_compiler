# Research: sources/llvm-project/clang/test/OpenMP/target_parallel_ast_print.cpp

Source group: `group-005930-41a851122402`
Grouped report: `Docs/researches/groups/group-005930-41a851122402_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_parallel_ast_print.cpp`
This is an AST-printer round-trip test for `#pragma omp target parallel`. It checks that Clang pretty-prints parsed OpenMP clauses in normalized form, both from source and from a PCH, and under both `-fopenmp` and `-fopenmp-simd`.

Important visible symbols are the allocator handle declarations (`omp_large_cap_mem_alloc`, `omp_default_mem_alloc`, etc.), template `S<T>` with `#pragma omp threadprivate(TS)`, template function `tmain`, and `main`. The test covers a broad clause surface: `allocate`, `default(none)`, `private`, `firstprivate`, `shared`, `if(target: ...)`, `if(parallel: ...)`, `num_threads`, `proc_bind`, multiple `reduction` forms, `uses_allocators`, `map`, `nowait`, `depend`, `defaultmap`, and `reduction(task, +:argc)`. `FileCheck` asserts normalization details such as implicit `map(i)` becoming `map(tofrom: i)` and canonical spacing/syntax in printed pragmas.

Its integration role is frontend-facing: it validates that AST printing preserves OpenMP semantics and uses canonical formatting for source regeneration, diagnostics, and tooling. Dependencies are the AST printer, OpenMP clause parsing, PCH serialization, and template instantiation printing. Risks are mostly formatting sensitivity and clause-canonicalization changes; even harmless pretty-printer tweaks will trip the checks. Study notes: this file is useful for seeing which clauses are normalized versus preserved verbatim, how template arguments are concretized in printed specializations, and how `threadprivate` is re-emitted for both the primary template and explicit specializations.

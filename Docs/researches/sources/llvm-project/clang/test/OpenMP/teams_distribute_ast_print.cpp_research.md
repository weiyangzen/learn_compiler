# Research: sources/llvm-project/clang/test/OpenMP/teams_distribute_ast_print.cpp

Source group: `group-005985-10f394281e56`
Grouped report: `Docs/researches/groups/group-005985-10f394281e56_research.md`

## `sources/llvm-project/clang/test/OpenMP/teams_distribute_ast_print.cpp`

- Purpose: AST-printing round-trip test for `#pragma omp target` + `teams distribute`, ensuring parsed directives print back in normalized canonical form.
- Important symbols:
  - Allocator handle declarations (`omp_thread_mem_alloc`, `omp_default_mem_alloc`, etc.) support `allocate(...)` clause printing.
  - `S`, `S7<T>`, `S8`: inheritance/template cases stressing member lookup and qualified names inside clauses.
  - `tmain<T, N>()` and `main()`: generic and non-generic loop cases with `private`, `firstprivate`, `collapse`, `default(none)`, reductions, `num_teams`, `thread_limit`.
- Dependencies/configuration:
  - `clang_cc1 -ast-print` plus `FileCheck`.
  - PCH round-trip is also exercised.
  - `-Wno-openmp-mapping` suppresses unrelated warnings.
- Integration role: validates AST pretty-print stability after parsing/semantic analysis, especially for canonicalized clause ordering, spacing, and qualified member expressions.
- Risks:
  - Formatting-sensitive: small printer changes break checks.
  - Template/inheritance name resolution may change printed spellings (`T::a`, `this->S::a`, `this->S7<S>::a`).
  - Clause canonicalization can expose duplicates that were spelled differently in source.
- Study notes:
  - The printed output often rewrites member references to canonical `this->...` forms.
  - `private(a) private(this->a) private(T::a)` in templates is a good probe for dependent-name normalization.
  - `S8::bar()` is the main allocator-clause example, including allocator handles in both `allocate(...)` and `shared(...)`.
  - The file checks both directive preservation and ordinary surrounding code printing, so it is useful for understanding how OpenMP clauses survive AST serialization/PCH.

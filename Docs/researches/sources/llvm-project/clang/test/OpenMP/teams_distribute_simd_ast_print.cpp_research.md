# Research: sources/llvm-project/clang/test/OpenMP/teams_distribute_simd_ast_print.cpp

Source group: `group-006007-1ad4271c0c2a`
Grouped report: `Docs/researches/groups/group-006007-1ad4271c0c2a_research.md`

## `sources/llvm-project/clang/test/OpenMP/teams_distribute_simd_ast_print.cpp`
- Purpose: AST printer regression for `#pragma omp teams distribute simd`, ensuring pretty-printed OpenMP clauses round-trip correctly across OpenMP 4.5, 5.0, and 5.1 feature sets.
- Important symbols/configuration: template bases `S7<T>`/`S8` exercise dependent-member spellings (`a`, `this->a`, `T::a`, `S7<S>::a`); `tmain<T,N>` and `main` cover clause combinations such as `private`, `firstprivate`, `shared`, `reduction`, `num_teams`, `thread_limit`, `simdlen`, `safelen`, `aligned`, `if(simd:...)`, `nontemporal`, and `order(...)`.
- Dependencies: uses `clang_cc1 -ast-print`, PCH replay, and `FileCheck` prefixes `OMP45`, `OMP50`, `OMP51`; no IR/runtime dependence.
- Integration role: guards source-to-AST-to-printed-source fidelity for OpenMP clause formatting, dependent-name canonicalization, and version-gated syntax differences like `if(simd: ...)` and `order(unconstrained: concurrent)`.
- Risks: AST printer tests are fragile to formatting changes even when semantics are unchanged; dependent-member printing (`private(this->S::a)`) is especially syntax-sensitive.
- Study notes: this file is a good reference for how Clang normalizes clause spelling in printed output, including removal of extra commas and canonical spacing around clause arguments.

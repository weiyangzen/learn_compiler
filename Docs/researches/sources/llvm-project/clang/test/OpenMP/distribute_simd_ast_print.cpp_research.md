# Research: sources/llvm-project/clang/test/OpenMP/distribute_simd_ast_print.cpp

Source group: `group-005863-e8440cdcb045`
Grouped report: `Docs/researches/groups/group-005863-e8440cdcb045_research.md`

## `sources/llvm-project/clang/test/OpenMP/distribute_simd_ast_print.cpp`
- Purpose: AST-printer regression for `#pragma omp distribute simd`, ensuring canonical pretty-printing across OpenMP 4.5, 5.0, 5.1, and 5.2, with and without PCH, and under `-fopenmp` / `-fopenmp-simd`.
- Important configuration: multiple `FileCheck` prefixes (`CHECK`, `OMP45`, `OMP50`, `OMP51`, `OMP52`) validate version-specific printed forms. `expected-no-diagnostics` confirms this is a pure round-trip/printing test.
- Important symbols: base `struct S`, template/base-inheritance classes `S7<T>` and `S8`, template `tmain<T,N>`, static/threadprivate variables `a` and `g`, and several distribute-simd pragmas with many clause combinations.
- What is being checked: printer canonicalization of member references (`a` -> `this->a`, `T::a`, `this->S::a`), clause ordering/spacing, normalized `linear(i: step(2))`, retention or omission of version-gated clauses like `if(simd: argc)`, and `order(concurrent)` vs `order(reproducible: concurrent)` in later OpenMP versions.
- Integration role: validates the AST-to-source pretty-printer, not parser diagnostics or IR. PCH runs ensure serialization does not perturb printed OpenMP constructs.
- Risks: very brittle to formatting/canonicalization changes; even harmless printer tweaks can invalidate many checks.
- Study notes: this file is useful when tracing how Clang normalizes user-written OpenMP syntax into its canonical printed form, especially for dependent base/member references and evolving clause syntax across spec versions.

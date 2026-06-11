# Research: sources/llvm-project/clang/test/OpenMP/parallel_masked_taskloop_simd_ast_print.cpp

Source group: `group-005898-8b8437db78ed`
Grouped report: `Docs/researches/groups/group-005898-8b8437db78ed_research.md`

## `sources/llvm-project/clang/test/OpenMP/parallel_masked_taskloop_simd_ast_print.cpp`
- Purpose: AST-printer regression test for valid `parallel masked taskloop simd` directives, including round-trip through PCH.
- Important symbols: `tmain<T, N>`, `foo()`, and `main`; clauses covered include `if(taskloop:)`, `if(parallel:)`, `if(simd:)`, `default`, `untied`, `priority`, `grainsize`, `num_tasks`, `reduction`, `allocate`, `simdlen`, `collapse`, `safelen`, `aligned`, `linear`, `filter`, `nontemporal`, and `order(concurrent)`.
- Configuration: `-ast-print` output is checked by `FileCheck`; duplicate runs with `-fopenmp` and `-fopenmp-simd`, plus PCH emit/include, ensure stable serialization.
- Dependencies/integration: exercises parser -> AST -> pretty-printer pipeline, especially normalized printing like `linear(c: step(b))` and spacing/canonical clause rendering.
- Risks: formatting-sensitive; even harmless AST printer spacing/order changes will break checks.
- Study notes: this file shows the canonical printed spellings Clang currently prefers for composite OpenMP clauses.

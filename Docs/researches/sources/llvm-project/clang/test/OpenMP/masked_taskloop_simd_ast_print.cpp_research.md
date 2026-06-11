# Research: sources/llvm-project/clang/test/OpenMP/masked_taskloop_simd_ast_print.cpp

Source group: `group-005878-ab94ddef3b78`
Grouped report: `Docs/researches/groups/group-005878-ab94ddef3b78_research.md`

## `sources/llvm-project/clang/test/OpenMP/masked_taskloop_simd_ast_print.cpp`
AST-print coverage for `omp masked taskloop simd`, including task clauses plus SIMD clauses such as `safelen`, `linear`, `aligned`, `simdlen`, `nontemporal`, and `order(concurrent)`. The templated `tmain` and `main` verify printed clause ordering and `if(taskloop: ...)` vs `if(simd: ...)` syntax under `OMP5`. It integrates the combined-directive parser/printer and is a useful reference for the canonical surface syntax Clang emits.

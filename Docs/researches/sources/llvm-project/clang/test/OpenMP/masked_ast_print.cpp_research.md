# Research: sources/llvm-project/clang/test/OpenMP/masked_ast_print.cpp

Source group: `group-005878-ab94ddef3b78`
Grouped report: `Docs/researches/groups/group-005878-ab94ddef3b78_research.md`

## `sources/llvm-project/clang/test/OpenMP/masked_ast_print.cpp`
AST-print round-trip test for plain `omp masked` and `masked filter(...)` inside a `parallel` region. The visible contract is that printed source preserves directive spelling and the filter expressions `1` and `a`. It integrates with parser + AST printer rather than codegen; the main study point is that `masked` is accepted in both `-fopenmp` and `-fopenmp-simd` parsing modes here.

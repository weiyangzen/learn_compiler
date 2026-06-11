# Research: sources/llvm-project/clang/test/OpenMP/masked_taskloop_ast_print.cpp

Source group: `group-005878-ab94ddef3b78`
Grouped report: `Docs/researches/groups/group-005878-ab94ddef3b78_research.md`

## `sources/llvm-project/clang/test/OpenMP/masked_taskloop_ast_print.cpp`
AST-print test for `omp masked taskloop` in templated and non-templated contexts, including `taskgroup`, `task_reduction`, `if(taskloop: ...)`, `default`, `untied`, `priority`, `grainsize`, `reduction`, `in_reduction`, `filter`, `allocate`, `collapse`, `nogroup`, and cancellation constructs inside the loop body. Important symbols are `tmain<T,N>` and the printed clause ordering. It integrates parser + AST printer for the combined directive; study note is that this file captures the canonical pretty-printed clause normalization, including comma spacing and combined-directive spelling.

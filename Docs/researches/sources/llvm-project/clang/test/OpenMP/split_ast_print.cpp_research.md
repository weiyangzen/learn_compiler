# Research: sources/llvm-project/clang/test/OpenMP/split_ast_print.cpp

Source group: `group-005916-364459b1abe1`
Grouped report: `Docs/researches/groups/group-005916-364459b1abe1_research.md`

## `sources/llvm-project/clang/test/OpenMP/split_ast_print.cpp`
AST dump/pretty-print round-trip test for the new OpenMP 6.0 `split` directive with `counts(...)` and `omp_fill` in different positions. Important functions are `fill_last`, `fill_first`, `fill_mid`, and `fill_only`, each asserting printed pragma spelling and `OMPSplitDirective`/`OMPCountsClause` presence in the AST. Dependencies are parser, AST serialization for directives, and `-ast-dump`/`-ast-print`. Risk is mostly AST node fidelity or pretty-printer normalization that might reorder `omp_fill`; study this as syntax-tree coverage, not codegen.

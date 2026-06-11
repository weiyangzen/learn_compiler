# Research: sources/llvm-project/clang/test/OpenMP/master_ast_print.cpp

Source group: `group-005879-664a94caebdb`
Grouped report: `Docs/researches/groups/group-005879-664a94caebdb_research.md`

## `sources/llvm-project/clang/test/OpenMP/master_ast_print.cpp`
Purpose: AST-printing round-trip test for `#pragma omp master`. It ensures printed source preserves the directive structure through direct parse and PCH reload.
Important symbols/configuration: `main`, static `a`, nested `#pragma omp parallel` then `#pragma omp master`, and `FileCheck` assertions on the pretty-printed output. Runs under both `-fopenmp` and `-fopenmp-simd`.
Dependencies/integration: covers AST serialization/deserialization and `StmtPrinter` behavior for the master directive. The PCH passes ensure no printing regressions after AST persistence.
Risks/study notes: simple but brittle to formatting changes in AST printing. Good minimal reference for expected canonical printed spelling of `master` regions.

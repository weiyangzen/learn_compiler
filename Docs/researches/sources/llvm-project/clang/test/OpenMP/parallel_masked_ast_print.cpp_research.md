# Research: sources/llvm-project/clang/test/OpenMP/parallel_masked_ast_print.cpp

Source group: `group-005897-d6dd242b206a`
Grouped report: `Docs/researches/groups/group-005897-d6dd242b206a_research.md`

## `sources/llvm-project/clang/test/OpenMP/parallel_masked_ast_print.cpp`
Purpose: AST-printer round-trip test for `parallel masked` across templates, inheritance, reductions, array sections, `copyin`, `proc_bind`, `filter`, `if(parallel: ...)`, and `threadprivate`. Important symbols are template classes `S7`, `S8`, `S<T>`, global `thrp`, and `tmain`; the `CHECK` lines assert canonical pretty-printing of qualified members like `this->S7<S1>::a` and reduction syntax. Integration role: protects source-to-AST-to-source fidelity rather than runtime behavior; risk is formatting/canonicalization churn in the printer.

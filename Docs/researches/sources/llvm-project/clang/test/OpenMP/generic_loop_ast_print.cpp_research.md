# Research: sources/llvm-project/clang/test/OpenMP/generic_loop_ast_print.cpp

Source group: `group-005873-fee7c089cb14`
Grouped report: `Docs/researches/groups/group-005873-fee7c089cb14_research.md`

## `sources/llvm-project/clang/test/OpenMP/generic_loop_ast_print.cpp`
Purpose: AST/pretty-print coverage for `#pragma omp loop` (“generic loop”) constructs.

Important symbols/configuration: template `templ_foo<T,C>` and `test()` exercise `collapse`, `reduction`, `lastprivate`, `bind(thread|parallel|teams)`, `order(concurrent)`, and nesting inside `target teams distribute parallel for`, `target teams`, `target`, and `teams`. Checks assert `OMPGenericLoopDirective` and related clause nodes survive AST dump and PCH round-trip, including explicit template specialization printing.

Dependencies/integration role: validates source-to-AST and AST-to-source fidelity for generic loop directives and nested target/team compositions.

Risks/study notes: this is structural coverage only. It is a good reference for how generic loop directives are represented when attached beneath other OpenMP constructs.

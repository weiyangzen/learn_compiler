# Research: sources/llvm-project/clang/test/OpenMP/parallel_generic_loop_ast_print.cpp

Source group: `group-005896-29b371248849`
Grouped report: `Docs/researches/groups/group-005896-29b371248849_research.md`

## `sources/llvm-project/clang/test/OpenMP/parallel_generic_loop_ast_print.cpp`
- Purpose: AST-printer regression test for newer `#pragma omp parallel loop` generic-loop form, including nesting under target/teams constructs and template instantiation printing.
- Important symbols: `templ_foo<T,C>`, `test`, `nobindingfunc`, and `bar`; clauses exercised include `collapse`, `reduction`, `lastprivate`, `bind(thread|parallel|teams)`, `order(concurrent)`, `firstprivate`, `num_threads`, `if`, `allocate`, `shared`, and `proc_bind(primary)`.
- Configuration: `-ast-print`, `FileCheck`, and PCH replay; expected-no-diagnostics means this is a round-trip/serialization test rather than a negative semantic file.
- Dependencies/integration: depends on AST printer support for OpenMP 5.x generic loop constructs and correct serialization of nested offloading-related directives (`target teams distribute parallel for`, `target teams`, `teams`).
- Risks: print-format normalization or clause reordering changes will break checks even if semantics are unchanged.
- Study notes: useful bridge from older `parallel for simd` tests to newer generic-loop syntax, especially how `bind(...)` and combined/nested directives print canonically.

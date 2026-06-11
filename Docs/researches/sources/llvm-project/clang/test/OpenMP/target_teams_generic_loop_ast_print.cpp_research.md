# Research: sources/llvm-project/clang/test/OpenMP/target_teams_generic_loop_ast_print.cpp

Source group: `group-005969-99da4dd253fb`
Grouped report: `Docs/researches/groups/group-005969-99da4dd253fb_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_teams_generic_loop_ast_print.cpp`
- Purpose: AST-printing regression test for `#pragma omp target teams loop` and template specialization printing.
- Important symbols/configuration: allocator handle declarations, template `templ_foo<T,C,D>()`, explicit specialization print expectations for `templ_foo<int,2,0>`, and `test()/nobindingfunc()/bar()` with varied clauses: `device`, `collapse`, `reduction`, `lastprivate`, `bind`, `num_teams`, `map`, `order(concurrent)`, `thread_limit`, `default(none)`, `uses_allocators`, `allocate`, `if`, `shared`, `depend`.
- Dependencies: `-ast-print`, `FileCheck`, PCH replay, and `-verify` with expected-no-diagnostics.
- Integration role: ensures the parser/AST preserve clause spelling and canonical pretty-printing across templates, specialization instantiation, and PCH loading for the newer generic loop form.
- Risks: AST-print tests are formatting-sensitive; whitespace, canonicalization, or clause-order changes can break them without semantic regressions. `map(MTX)` normalizing to `map(tofrom: MTX)` is an intentional pretty-printer behavior under test.
- Study notes: this file is mainly about surface syntax fidelity, not lowering. It is useful for seeing what Clang considers canonical printed OpenMP clause forms, especially defaulted `map` kinds and fully instantiated template arguments.

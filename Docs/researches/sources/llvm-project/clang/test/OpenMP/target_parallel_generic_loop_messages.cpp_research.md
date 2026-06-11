# Research: sources/llvm-project/clang/test/OpenMP/target_parallel_generic_loop_messages.cpp

Source group: `group-005937-15007fe5763f`
Grouped report: `Docs/researches/groups/group-005937-15007fe5763f_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_parallel_generic_loop_messages.cpp`
- Purpose: semantic diagnostics test for invalid `#pragma omp target parallel loop` usage, especially nesting restrictions and clause validation.
- Important symbols/configuration: `foo()` enumerates negative cases for non-loop statements, illegal nested `barrier`, `masked`, and `ordered` regions, duplicate `bind/collapse/nowait/num_threads/proc_bind` clauses, malformed `bind` and `order` arguments, undeclared identifiers in `private`/`reduction`, and invalid `lastprivate` targets. `templ_test<T, C>` adds template-instantiated `collapse(C)` and `lastprivate` failures.
- Dependencies visible here: only Clang frontend verification (`-verify`) with `-fopenmp` and `-Wuninitialized`; expected diagnostics are embedded inline with source locations and one instantiation note from `bar()`.
- Integration role: guards parser/Sema rules for the combined `target parallel loop` construct, including OpenMP 5.1 nesting constraints and clause-specific validation in both direct and template-instantiated code paths.
- Risks: diagnostics tests are brittle to wording changes, note placement changes, or altered template instantiation reporting. They intentionally lock down user-facing error text.
- Study notes: this file is best read as a catalog of Sema rules. The repeated `bind(thread)` usage makes it clear the test is about validating the combined directive’s clause surface rather than runtime code generation.

# Research: sources/llvm-project/clang/test/OpenMP/parallel_sections_firstprivate_messages.cpp

Source group: `group-005907-21ae65c23a4b`
Grouped report: `Docs/researches/groups/group-005907-21ae65c23a4b_research.md`

## `sources/llvm-project/clang/test/OpenMP/parallel_sections_firstprivate_messages.cpp`
- Purpose: broad diagnostic matrix for `firstprivate` on `parallel sections`, including parse errors, type validity, copy-construction requirements, threadprivate rejection, and interactions with `allocate`, `lastprivate`, nested `parallel`, and templates.
- Important symbols/config: helper types `S1`-`S6` encode incomplete types, private copy ctors, const objects, and assignability; `h`/`A::x` are `threadprivate`; `foomain<I,C>` forces template-instantiation diagnostics; `omp_default_mem_alloc` is used to validate malformed `allocate(...)`.
- Integration/risk/study: this is a high-coverage Sema regression test for data-sharing analysis and constructor accessibility. Risks are diagnostic churn and spec changes around clause composition; study which cases are expected OK (`ba`, `ca`, `da`, static members, references) versus intentionally rejected.

# Research: sources/llvm-project/clang/test/OpenMP/parallel_severity_messages.cpp

Source group: `group-005907-21ae65c23a4b`
Grouped report: `Docs/researches/groups/group-005907-21ae65c23a4b_research.md`

## `sources/llvm-project/clang/test/OpenMP/parallel_severity_messages.cpp`
- Purpose: OpenMP 6.0 parser/Sema test for the newer `severity(fatal|warning)` clause on `parallel`.
- Important coverage: correct forms, missing/empty/unterminated clauses, invalid keywords/macros/template parameters, duplicate `severity` clauses, coexistence with `num_threads`, and ignored extra tokens after pragma parsing.
- Integration/risk/study: this is a forward-looking clause-table regression test rather than a `parallel sections` test. Main risk is spec churn for OpenMP 6.0 wording or clause availability; study it as a minimal template for adding new enum-like clause diagnostics.

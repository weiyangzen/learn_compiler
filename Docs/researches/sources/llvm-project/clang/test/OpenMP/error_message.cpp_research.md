# Research: sources/llvm-project/clang/test/OpenMP/error_message.cpp

Source group: `group-005867-c8158abc542a`
Grouped report: `Docs/researches/groups/group-005867-c8158abc542a_research.md`

## `sources/llvm-project/clang/test/OpenMP/error_message.cpp`
- Purpose: diagnostic test for the `omp error` directive’s placement rules, clause syntax, message handling, and executable vs non-executable context semantics.
- Important symbols/configuration: top-level `#pragma omp error severity(warning) message("msg") at(compilation)`, templated `tmain<T>()`, many “immediate substatement” negative cases, `at(...)`, `severity(...)`, repeated `message(...)`, string-literal vs variable message forms, and class-scope usage.
- Dependencies: OpenMP parser/sema, context tracking for executable regions, and version-independent diagnostics for the new directive.
- Integration role: locks in when `omp error` is compile-time-diagnosed versus deferred to runtime, and what clause combinations are legal.
- Risks: many tests rely on precise recovery and exact wording like `ERROR`/`WARNING`; implementation cleanups can cause churn.
- Study notes: this file is the semantic contract for `omp error`; use it before reading the codegen test.

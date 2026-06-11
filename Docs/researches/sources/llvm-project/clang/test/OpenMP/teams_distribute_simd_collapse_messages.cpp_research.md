# Research: sources/llvm-project/clang/test/OpenMP/teams_distribute_simd_collapse_messages.cpp

Source group: `group-006008-048ab70e7f74`
Grouped report: `Docs/researches/groups/group-006008-048ab70e7f74_research.md`

## `sources/llvm-project/clang/test/OpenMP/teams_distribute_simd_collapse_messages.cpp`

- Purpose: parser and semantic diagnostics test for the `collapse` clause on `#pragma omp teams distribute simd`, under both `-fopenmp` and `-fopenmp-simd`.
- Important symbols/config:
  - `foo()`, `foobool(int)`, forward-declared `struct S1`, and template `tmain<T, S, N, ST>()`.
  - `RUN:` lines cover default C++, C++98, and C++11 because some constant-expression diagnostics differ by language mode.
  - `expected-error`, `expected-warning`, and `expected-note` annotations are the test oracle.
- Dependencies visible in the file:
  - Clang `-verify` diagnostics infrastructure.
  - OpenMP pragma parsing/semantic analysis for `target`, `teams distribute simd`, and `collapse`.
  - Template instantiation notes are part of the expected behavior.
- Integration role:
  - Exercises malformed syntax: missing `(`, empty `()`, missing `)`, extra tokens.
  - Exercises semantic checks: integral constant expression requirement, strictly positive value requirement, duplicate `collapse` clauses, and requiring enough nested `for` loops to match the collapse count.
  - Uses both dependent and non-dependent template contexts to ensure diagnostics survive instantiation.
- Risks:
  - Diagnostic wording is intentionally exact; minor text changes in Clang will break the test.
  - Some expectations are duplicated for `-fopenmp` and `-fopenmp-simd`, so behavior drift between the two modes would show up here.
  - Language-version branches mean refactors to constant-expression diagnostics can require multiple updates.
- Study notes:
  - The file is mainly a catalog of negative cases for `collapse`.
  - Useful edge cases: non-value names (`S`, `S1`), non-ICE function calls, negative values, and “expected N loops but found only 1”.
  - The nested `collapse(collapse(...` example is intentionally malformed and also checks template-instantiation note plumbing.

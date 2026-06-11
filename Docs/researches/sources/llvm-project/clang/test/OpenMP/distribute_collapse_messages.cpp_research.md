# Research: sources/llvm-project/clang/test/OpenMP/distribute_collapse_messages.cpp

Source group: `group-005850-50f7409d302d`
Grouped report: `Docs/researches/groups/group-005850-50f7409d302d_research.md`

## `sources/llvm-project/clang/test/OpenMP/distribute_collapse_messages.cpp`
- Purpose: parser/sema negative test for the `collapse` clause on `#pragma omp distribute`.
- Important symbols/configuration: helper `foo`, runtime-valued `foobool`, incomplete type `S1`, template `tmain<T,S,N,ST>`, and `main`; the file runs under plain OpenMP and `-fopenmp-simd`, with both C++98 and C++11 modes.
- Diagnostic coverage visible in the source:
  - missing parentheses or expressions after `collapse`
  - non-constant expressions (`argc`, `foobool(...)`)
  - nonpositive values (`ST`, `-5`, `N`)
  - duplicate `collapse` clauses on one directive
  - non-value/type misuse (`S`, `S1`)
  - malformed expressions and extra trailing tokens
  - mismatch between `collapse(n)` and the number of following loops
  - non-loop statement after the directive
- Dependencies: Clang `-verify` comments drive the test; several expectations are mode-dependent through `#if __cplusplus <= 199711L`.
- Integration role: this protects front-end diagnostics for OpenMP clause parsing and loop-count validation, including template-instantiation paths where dependent arguments become invalid only after substitution.
- Risks: highly coupled to exact diagnostic text/counts and note placement. Even wording improvements, constant-evaluation refactors, or changes in template note emission can fail the test.
- Study notes: the most interesting cases are the template instantiations, because they verify that `collapse` argument validation is deferred/resolved correctly for dependent expressions and that loop-count errors still point back to the clause site.

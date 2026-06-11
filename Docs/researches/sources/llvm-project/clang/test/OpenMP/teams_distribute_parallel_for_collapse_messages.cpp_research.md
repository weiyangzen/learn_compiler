# Research: sources/llvm-project/clang/test/OpenMP/teams_distribute_parallel_for_collapse_messages.cpp

Source group: `group-005992-a7ec404178b9`
Grouped report: `Docs/researches/groups/group-005992-a7ec404178b9_research.md`

## `sources/llvm-project/clang/test/OpenMP/teams_distribute_parallel_for_collapse_messages.cpp`
- Purpose: semantic/diagnostic coverage for malformed or invalid `collapse` clauses on `target teams distribute parallel for`.
- Configuration: run under default C++, C++98, and C++11, and under both `-fopenmp` and `-fopenmp-simd`; diagnostics are encoded inline with `expected-error`, `expected-warning`, and `expected-note`.
- Important symbols: template `tmain<T,S,N,ST>`, helper `foobool`, forward-declared `S1`, and `main`; these provide dependent expressions, type/value confusion, and instantiation-triggered diagnostics.
- Dependencies visible in source: front-end parsing and Sema only; no runtime/codegen expectations. The test exercises constant-expression evaluation, template substitution, loop-shape validation, and pragma parser recovery.
- Integration role: ensures Clang rejects missing parentheses, empty clauses, non-ICE expressions, non-positive values, duplicate `collapse` clauses, type names used as values, malformed assignments, and mismatches between requested collapsed depth and actual loop nesting.
- Risks: diagnostic wording and note placement are tightly asserted, so parser recovery or Sema phrasing changes will break the test even if behavior remains correct. Template-instantiation notes are also easy to destabilize.
- Study notes: two recurring invariants are checked repeatedly: the `collapse` argument must be a strictly positive integral constant expression, and the statement immediately following the directive must provide exactly as many perfectly nested `for` loops as requested.

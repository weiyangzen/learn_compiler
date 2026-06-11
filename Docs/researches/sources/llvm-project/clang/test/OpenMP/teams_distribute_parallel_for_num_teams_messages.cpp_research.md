# Research: sources/llvm-project/clang/test/OpenMP/teams_distribute_parallel_for_num_teams_messages.cpp

Source group: `group-005995-10f55ed527c9`
Grouped report: `Docs/researches/groups/group-005995-10f55ed527c9_research.md`

## `sources/llvm-project/clang/test/OpenMP/teams_distribute_parallel_for_num_teams_messages.cpp`
- Purpose: diagnostic coverage for the `num_teams(...)` clause on `teams distribute parallel for`, including parsing, duplicate-clause rejection, type checking, and constant-value constraints.
- Configuration: built under both `-fopenmp` and `-fopenmp-simd` with `-verify`; `-ferror-limit 100` ensures the file can accumulate many expected failures.
- Important symbols: forward-declared `S1`, template `tmain<T, C>`, local integral `z`, and clause expressions using template non-type parameter `C`, type parameter `T`, conditional expressions, and negative/FP literals.
- Dependencies/integration: exercises Clang’s clause parser and semantic checks for integral/unscoped-enum requirement and positivity. Template instantiation is used to show that a valid non-type template parameter can feed `num_teams(C)`.
- Main expectations: missing parentheses and empty clauses diagnose; `T`/`S1` as types are rejected as non-values; `char*` and `double` expressions are rejected on type; duplicate `num_teams` clauses are disallowed; strictly negative integer constants are rejected, while unsigned negative spelling like `-10u` is accepted by these tests because it is an unsigned integral expression after usual conversions.
- Risks/study notes: the acceptance of `-10u` is easy to misread; this file documents actual semantic treatment rather than intuitive intent. It is useful for studying how OpenMP clause checking composes with C++ constant-expression and type-conversion rules.

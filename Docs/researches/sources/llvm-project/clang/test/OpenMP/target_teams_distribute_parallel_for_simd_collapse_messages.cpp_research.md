# Research: sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_simd_collapse_messages.cpp

Source group: `group-005956-1026cdb795fb`
Grouped report: `Docs/researches/groups/group-005956-1026cdb795fb_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_simd_collapse_messages.cpp`
- Purpose: parser/semantic diagnostics test for malformed or invalid `collapse` clauses on `target teams distribute parallel for simd`.
- Important symbols: helper `foo()`, `foobool(int)`, forward declaration `struct S1`, and template `tmain<T,S,N,ST>` provide dependent and non-dependent contexts so diagnostics are checked both before and after template instantiation.
- Diagnostic surface: missing parentheses, empty clause, non-constant expressions, non-positive values, extra tokens, repeated `collapse` clauses, type names used as values, invalid assignment expressions, too few nested loops for the requested collapse count, and non-loop statements after the pragma.
- Configuration: runs under `-fopenmp` and `-fopenmp-simd`, across default/C++98/C++11. The file uses `expected-error`, `expected-warning`, and `expected-note` annotations, including version-dependent messages gated on `__cplusplus`.
- Dependencies/integration: this is front-end-only coverage for pragma parsing, constant-expression validation, and template-instantiation diagnostics; no runtime or IR assumptions.
- Risks: wording-sensitive. Any diagnostic text change, note location shift, or change in template-dependent evaluation timing can break the test.
- Study notes: good file for understanding how Clang distinguishes parse failures from semantic OpenMP clause validation, and how dependent expressions defer errors until template instantiation.

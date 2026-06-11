# Research: sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_simd_num_threads_messages.cpp

Source group: `group-005961-53ab47e21967`
Grouped report: `Docs/researches/groups/group-005961-53ab47e21967_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_simd_num_threads_messages.cpp`
- Purpose: validates `num_threads` clause diagnostics for the same composite directive, including template-instantiated edge cases.
- Configuration: minimal `// RUN:` coverage under `-fopenmp` and `-fopenmp-simd` with `-Wuninitialized`.
- Important symbols: `foo`, `foobool`, forward-declared `S1`, template `tmain<T,S,N>`, and recursive-looking `num_threads(tmain<int, char, -1>(...` parse-error case in `main`.
- Coverage focus: missing/empty clause syntax, extra tokens, non-integral expressions, duplicate `num_threads`, invalid use of type names, assignment expressions inside the clause, positivity requirements, and template non-type parameter `N`.
- Dependencies: uses parser recovery, integral-type enforcement, clause-duplication logic, and template instantiation notes.
- Integration role: companion regression file to `num_teams`, but for thread-count semantics in the parallel component of the directive.
- Risks: one expected diagnostic is intentionally loose (`{{integral }}`), which suggests historical instability in exact wording; malformed nested `num_threads(` syntax may shift parse paths.
- Study notes: the file shows that positivity can be enforced on constant template arguments (`N`) while nonconstant expressions like `argc + k` are accepted syntactically.

# Research: sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_simd_num_teams_messages.cpp

Source group: `group-005961-53ab47e21967`
Grouped report: `Docs/researches/groups/group-005961-53ab47e21967_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_simd_num_teams_messages.cpp`
- Purpose: validates `num_teams` clause parsing and semantic checks on the composite directive.
- Configuration: simple C++11 `// RUN:` coverage under `-fopenmp` and `-fopenmp-simd`, with `-ferror-limit 100`.
- Important symbols: `foo`, `foobool`, forward-declared `S1`, and template `tmain<T,C>` that tests both template type/value substitution and runtime expressions.
- Coverage focus: missing parentheses, empty clause, unmatched parens, extra trailing tokens, non-integral expressions (`char *`, `double`), duplicate `num_teams`, invalid type names, and positivity checks.
- Dependencies: relies on expression-type checking, constant-value checking for negative literals, and duplicate-clause tracking.
- Integration role: narrow regression file ensuring team-count clause validation remains correct when attached to the long combined directive spelling.
- Risks: not broad, but wording for integral-type diagnostics can vary; template-related notes tie expectations to instantiation paths.
- Study notes: useful contrast with `num_threads`; both clauses share grammar shape but target different runtime quantities.

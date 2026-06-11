# Research: sources/llvm-project/clang/test/OpenMP/target_teams_distribute_num_teams_messages.cpp

Source group: `group-005947-dbdee36c466d`
Grouped report: `Docs/researches/groups/group-005947-dbdee36c466d_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_teams_distribute_num_teams_messages.cpp`
- Purpose: diagnostics for `num_teams` on `target teams distribute`, including expression typing, positivity rules, duplicate clauses, and the newer multi-expression `ompx_bare` form.
- Important symbols/config: template `tmain<T,C>()` mirrors `main()`; negative cases include undeclared `T/S1`, missing parens, extra tokens, pointer-typed ternaries, negative and floating values, duplicate `num_teams`, and arity checks for both `num_teams` and `thread_limit`.
- Dependencies/integration: covers OpenMP clause parsing plus semantic validation for integral/unscoped-enum expressions and extension-specific `target teams ompx_bare` limits.
- Risks/study notes: concise reference for how Clang validates team-shaping clauses; especially notable is the separation between standard `target teams distribute` arity and the `ompx_bare` special-case allowance of up to three expressions.

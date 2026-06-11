# Research: sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_num_threads_messages.cpp

Source group: `group-005953-b9c32038d380`
Grouped report: `Docs/researches/groups/group-005953-b9c32038d380_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_num_threads_messages.cpp`
Purpose: negative coverage for `num_threads` on the same directive, parallel to the `num_teams` file but with extra emphasis on template instantiation and parser recovery.

Important symbols/configuration: `foobool`, `struct S1`, and template `tmain<T, S, N>` create cases where identifiers may name types, values, or bad non-type template arguments. The test covers malformed parentheses, non-integral expressions from `argv`, duplicate `num_threads` clauses, invalid value names (`S`, `S1`), assignment expressions inside the clause, and positivity checks such as `num_threads(-5)` and dependent `num_threads(N)`.

Dependencies/integration role: this is another Clang `verify` Sema/parser regression file, but it also intentionally stresses recovery with a nested malformed spelling `num_threads (num_threads(tmain<int, char, -1>(argc, argv)` to force both parse notes and template-instantiation notes. Risk: one diagnostic check is intentionally loose (`{{integral }}`), which suggests wording instability in that path. Study note: compared with `num_teams`, this file is a better example of how malformed clauses can still propagate into template instantiation diagnostics.

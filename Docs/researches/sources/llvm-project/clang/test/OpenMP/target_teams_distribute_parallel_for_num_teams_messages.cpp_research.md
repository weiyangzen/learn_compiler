# Research: sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_num_teams_messages.cpp

Source group: `group-005953-b9c32038d380`
Grouped report: `Docs/researches/groups/group-005953-b9c32038d380_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_num_teams_messages.cpp`
Purpose: validate `num_teams` clause diagnostics for syntax, type checking, multiplicity, and value constraints in both template and non-template contexts.

Important symbols/configuration: `foobool`, forward-declared `struct S1`, and template `tmain<T, C>` create dependent and non-dependent cases; `main` repeats the same patterns concretely. Tested forms include missing parentheses, empty arguments, extra trailing `)`, non-integral expressions (`char *`, `double`), duplicate `num_teams`, invalid type-name usage (`T`, `S1`), negative constants, and the two-expression form via `num_teams(1, 2, 3)` producing “only two expressions allowed”.

Dependencies/integration role: this file exercises OpenMP clause parsing plus C++ template instantiation diagnostics, including `expected-note` chains from template parameters and instantiation sites. It also lightly cross-checks neighboring clause parsing with `thread_limit(1, 2, 3)`. Risk: dependent-expression diagnostics can shift if template Sema changes, and the accepted `-10u` case is easy to misread if studying only negative literals. Study note: this file is a good reference for what `num_teams` accepts structurally versus what it validates semantically after parsing.

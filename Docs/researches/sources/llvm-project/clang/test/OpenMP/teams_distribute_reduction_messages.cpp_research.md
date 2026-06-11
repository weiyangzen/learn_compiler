# Research: sources/llvm-project/clang/test/OpenMP/teams_distribute_reduction_messages.cpp

Source group: `group-006007-1ad4271c0c2a`
Grouped report: `Docs/researches/groups/group-006007-1ad4271c0c2a_research.md`

## `sources/llvm-project/clang/test/OpenMP/teams_distribute_reduction_messages.cpp`
- Purpose: exhaustive diagnostic matrix for `reduction(...)` on `teams distribute`, spanning OpenMP 4.5, 5.1, 5.2, and 6.0 semantics plus C++98/C++11 modes.
- Important symbols: large type zoo (`S1`–`S6`) probes incomplete types, private operators, arithmetic-type requirements for `min/max`, inaccessible constructors, missing assignment, and overloaded operator availability; `h`/`B::x` are threadprivate; template `tmain<T>` duplicates cases for `int` and `float`; `omp_default_mem_alloc` is used in malformed `allocate` syntax.
- Configuration/dependencies: `-verify=expected,omp45/51/52/60` with version-specific diagnostics, especially minus-reduction deprecation and `task` modifier rules.
- Integration role: validates parser recovery, reduction-identifier legality, list-item restrictions, const/reference alias rules, duplicate appearances, same-object-in-all-threads constraints, and OpenMP-version deltas.
- Risks: one of the most brittle styles of Clang test because it depends on exact diagnostic text, exact counts, and version-conditional behavior across many language modes.
- Study notes: this file is valuable for understanding OpenMP reduction semantics around references and aliases (`j`, `p`, `q`, `r`), where the key rule is object identity across threads rather than just type correctness.

# Research: sources/llvm-project/clang/test/OpenMP/target_teams_distribute_defaultmap_messages.cpp

Source group: `group-005944-e537cf4130a1`
Grouped report: `Docs/researches/groups/group-005944-e537cf4130a1_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_teams_distribute_defaultmap_messages.cpp`
Purpose: diagnostics matrix for `defaultmap(...)` clause parsing across OpenMP 4.5, 5.0, 5.1, and 5.2.

Important symbols/configuration:
- Uses multi-prefix verification: `expected`, `omp45`, `omp5`, `omp51`, `omp52`, `omp5x`.
- Both template `tmain` and non-template `main` contain the same malformed cases.
- Cases probe modifier/value grammar such as `defaultmap(tofrom:scalar)`, missing `:`, missing kinds, and version-specific accepted map categories including `present` and `all`.

Dependencies/integration role:
- Encodes the evolving OpenMP grammar directly in compiler diagnostics.
- Validates parser recovery around mixed modifier/category syntax.

Risks:
- Highly coupled to exact version-specific wording and accepted token lists.
- Duplicated template/non-template coverage means any wording change must be updated twice.

Study notes:
- OpenMP 4.5 only expects `tofrom:scalar` style semantics, so many newer forms intentionally degrade into “missing ':'” plus older-style errors.
- The 5.2-specific `all` category and 5.1+/5.2 `present` handling are the main version split.

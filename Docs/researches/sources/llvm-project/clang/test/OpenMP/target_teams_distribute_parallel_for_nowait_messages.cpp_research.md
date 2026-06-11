# Research: sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_nowait_messages.cpp

Source group: `group-005953-b9c32038d380`
Grouped report: `Docs/researches/groups/group-005953-b9c32038d380_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_nowait_messages.cpp`
Purpose: version-sensitive diagnostics for `nowait` on `target teams distribute parallel for`, contrasting OpenMP 4.5/5.1/5.2 behavior with OpenMP 6.0 behavior.

Important symbols/configuration: multiple `RUN:` lines vary `-fopenmp-version` across `45`, `51`, `52`, and `60`, and use separate verify prefixes `omp-52-and-earlier` vs `omp-60-and-later`; `foo()` and `main()` provide simple loop bodies. The malformed forms exercise `nowait(`, `nowait(argc))`, `nowait(3.14)`, assignment expressions, ternaries, and an undeclared identifier `S1`, sometimes combined with `device(-10u)` to confirm neighboring clauses still parse.

Dependencies/integration role: this is a regression test for spec-version-gated parsing rules in Clang’s OpenMP front end. Before 6.0, many `nowait(...)` spellings are treated as trailing junk; in 6.0, they are parsed as clause syntax and must produce real parse/name lookup errors. Risk: the file is tightly coupled to versioned diagnostic policy, so spec or wording changes can invalidate many checks at once. Study note: this file is mostly about grammar evolution, not runtime semantics.

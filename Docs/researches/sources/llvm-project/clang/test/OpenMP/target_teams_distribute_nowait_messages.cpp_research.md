# Research: sources/llvm-project/clang/test/OpenMP/target_teams_distribute_nowait_messages.cpp

Source group: `group-005947-dbdee36c466d`
Grouped report: `Docs/researches/groups/group-005947-dbdee36c466d_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_teams_distribute_nowait_messages.cpp`
- Purpose: versioned parsing test for `nowait` on `target teams distribute`, showing older recovery behavior versus stricter OpenMP 6.0 parsing.
- Important symbols/config: RUN lines distinguish `omp-52-and-earlier` from `omp-60-and-later`; `main()` feeds malformed `nowait(...)` spellings, mixed `device(...)`, expressions, assignments, ternaries, and undeclared identifiers.
- Dependencies/integration: depends on clause grammar/version tables for `nowait`, and on parser recovery rules that previously treated trailing tokens as ignored junk.
- Risks/study notes: narrow but important standards-evolution test; the key study point is that OpenMP 6.0 changes this from mostly warning-based extra-token recovery to real parse errors for argument-like `nowait(...)`.

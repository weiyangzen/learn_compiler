# Research: sources/llvm-project/clang/test/OpenMP/target_teams_nowait_messages.cpp

Source group: `group-005976-3684bba96d6f`
Grouped report: `Docs/researches/groups/group-005976-3684bba96d6f_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_teams_nowait_messages.cpp`
- Purpose: versioned parsing test for `nowait` on `target teams`, showing legacy token-ignoring behavior through OpenMP 5.2 and stricter expression parsing in 6.0.
- Important symbols/configuration: `// RUN:` matrix spans OpenMP `45/51/52/60` and both `-fopenmp`/`-fopenmp-simd`, with diagnostic groups `omp-52-and-earlier` vs `omp-60-and-later`; cases include malformed `nowait(`, `nowait (3.14)`, assignment expressions, ternaries, and undeclared identifier `S1`.
- Dependencies: depends on parser/version gating rather than runtime; `device(-10u)` is present to ensure surrounding clause parsing still works.
- Integration role: isolates a spec-evolution boundary for one clause so regressions in OpenMP 6.0 parsing do not get hidden inside larger directive tests.
- Risks: tightly coupled to diagnostic policy for clause parsing; if Clang changes whether `nowait(expr)` is treated as extra tokens or as a hard parse error, expected groups must be updated.
- Study notes: compare lines where 5.2 emits only warnings with 6.0 emitting `expected expression`/`expected ')'`; that is the core behavior under test.

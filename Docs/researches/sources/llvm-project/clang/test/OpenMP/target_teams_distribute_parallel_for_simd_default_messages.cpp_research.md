# Research: sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_simd_default_messages.cpp

Source group: `group-005956-1026cdb795fb`
Grouped report: `Docs/researches/groups/group-005956-1026cdb795fb_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_simd_default_messages.cpp`
- Purpose: diagnostics test for the `default(...)` clause on this combined target directive, including version-gated handling of `default(firstprivate)` and `default(private)`.
- Important symbols: only `foo()`, file-scope `x`, anonymous-namespace `y`, and `main(argc, argv)` are needed. `default(none)` is used to force explicit data-sharing checks on `argc`.
- Configuration: runs under plain OpenMP, `-fopenmp-simd`, and OpenMP 5.0 via `-fopenmp-version=50 -DOMP50`.
- Diagnostic coverage: missing/empty parentheses, invalid clause values, duplicate `default` clauses, missing explicit data-sharing with `default(none)`, and version errors for `firstprivate`/`private` defaults prior to OpenMP 5.1.
- Dependencies/integration: front-end clause parsing and semantic version gating only; the anonymous namespace/global variables ensure shared state is available when testing default-sharing behavior.
- Risks: tied to exact accepted keyword set and the chosen wording for version diagnostics; if Clang updates OpenMP 5.1 support messaging, this will need edits.
- Study notes: concise reference for which `default` forms are accepted on this directive and how OpenMP version checks are enforced independently from general parse validity.

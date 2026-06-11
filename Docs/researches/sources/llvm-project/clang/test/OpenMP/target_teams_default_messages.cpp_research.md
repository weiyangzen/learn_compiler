# Research: sources/llvm-project/clang/test/OpenMP/target_teams_default_messages.cpp

Source group: `group-005943-e7e3cfb61947`
Grouped report: `Docs/researches/groups/group-005943-e7e3cfb61947_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_teams_default_messages.cpp`
- Purpose: parser/semantic diagnostics test for the `default(...)` clause on `#pragma omp target teams`.
- Important configuration: runs under default OpenMP, `-fopenmp-simd`, and OpenMP 5.0 with `OMP50`; warnings enabled with `-Wuninitialized`.
- Important symbols: `main` contains intentionally malformed clauses (`default`, `default(`, duplicate `default`, bad identifier `x`) and semantic checks for `default(none)` requiring explicit data-sharing on `argc`.
- Version-specific behavior: under `OMP50`, `default(firstprivate)` and `default(private)` are expected to error because those attributes require OpenMP 5.1+.
- Dependencies/integration: covers parser recovery, clause duplication detection, data-sharing diagnostics, and version-gated semantic validation in Sema OpenMP.
- Risks: diagnostic wording and version thresholds are exact-match sensitive; small parser message changes can break the test.
- Study notes: this file is a pure diagnostics harness; the nested `parallel default(shared)` case confirms outer `target teams default(none)` still governs variable-sharing requirements.

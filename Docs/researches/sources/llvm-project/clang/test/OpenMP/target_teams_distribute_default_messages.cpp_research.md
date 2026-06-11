# Research: sources/llvm-project/clang/test/OpenMP/target_teams_distribute_default_messages.cpp

Source group: `group-005944-e537cf4130a1`
Grouped report: `Docs/researches/groups/group-005944-e537cf4130a1_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_teams_distribute_default_messages.cpp`
Purpose: diagnostics coverage for the `default(...)` clause on `target teams distribute`, including version-gated OpenMP 5.x behavior.

Important symbols/configuration:
- Runs under baseline OpenMP and with `-fopenmp-version=50 -DOMP50`.
- Tests accepted keywords set, duplicate `default` rejection, `default(none)` data-sharing enforcement, and version errors for `default(firstprivate)` / `default(private)`.

Dependencies/integration role:
- Checks clause parsing plus semantic enforcement of implicit/explicit data-sharing on target teams distribute directives.
- Uses globals `x` and internal `y` to ensure captured variables exist for the newer-clause cases.

Risks:
- Diagnostic text for allowed keyword lists is exact and version-sensitive.
- OpenMP version policy changes would require coordinated update of both accepted syntax and error wording.

Study notes:
- `default(none)` is the only case here that tests downstream variable-use diagnostics (`argc` must be explicitly scoped).
- `firstprivate`/`private` are intentionally rejected for OpenMP 5.0, documenting the frontend’s version gate at 5.1+.

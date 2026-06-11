# Research: sources/llvm-project/clang/test/OpenMP/target_teams_distribute_depend_messages.cpp

Source group: `group-005944-e537cf4130a1`
Grouped report: `Docs/researches/groups/group-005944-e537cf4130a1_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_teams_distribute_depend_messages.cpp`
Purpose: diagnostics test for `depend(...)` clause syntax and semantic validation on `target teams distribute` across OpenMP 4.5, 5.0, and 5.1.

Important symbols/configuration:
- Verification prefixes split accepted dependency kinds by version: `omp4`, `omp5`, `omp51`.
- Test data includes a user-defined `vector` with `operator[]`, vector type `V`, undeclared `x`, `S1`, array sections on `argv`/`env`, and invalid lvalue expressions.
- Cases cover missing clause syntax, bad dependency kinds (`source`, malformed `depobj`-like forms), duplicate/malformed item lists, non-addressable expressions, and array-section shape errors.

Dependencies/integration role:
- Stresses pragma parser recovery plus semantic rules for acceptable dependence objects and array sections.
- Versioned diagnostics document support expansion to `depobj` and `inoutset`.

Risks:
- Very wording-sensitive; many cases deliberately stack parser and semantic errors.
- Depends on exact classification of expressions like overloaded `operator[]` and vector subscripts.

Study notes:
- Array-section validation is a major theme: unknown bounds, negative lengths, zero-length sections, nested section misuse, and non-array bases are all covered.
- `auto arr = x;` is a deliberate undeclared-identifier error to ensure ordinary semantic failures do not suppress pragma diagnostics.

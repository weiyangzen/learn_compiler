# Research: sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_map_messages.cpp

Source group: `group-005952-3c5e30969205`
Grouped report: `Docs/researches/groups/group-005952-3c5e30969205_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_map_messages.cpp`
Purpose: parser and semantic diagnostics test for `map(...)` on `target teams distribute parallel for`, including OpenMP 4.5/5.0/5.1/5.2 rule changes and `-fno-openmp-extensions`.

Important symbols/configuration:
- `RUN:` matrix uses `lt50`, `ge50`, `lt51`, `ge51`, and `omp52` verify prefixes.
- Fixtures include incomplete `S1`, structured types `S2`–`S5`, `threadprivate(h)`, alias `from`, template `tmain<T,I>()`, pointer/reference/array-section cases, and nested `target data` regions to test inherited mapping conflicts.
- Clause coverage includes malformed syntax, invalid map types, array section bounds/length errors, scalar and aggregate mapping, mapping of static members, duplicate mappings, pointer-plus-derived-section conflicts, map type modifiers (`always`, `close`, `present`, `mapper`), and prohibition of `release`/`delete` on this directive.

Dependencies/integration role:
- Depends on OpenMP map-clause parsing, map-type/version gating, addressable-lvalue checks, section-subset evaluation, and data-mapping conflict analysis across nested target regions.
- The template cases verify that mapping diagnostics still work with dependent element type `T` and dependent extent `I`.

Risks:
- Version-conditioned expectations are dense; small spec-interpretation changes can require coordinated edits across many verify prefixes.
- Duplicate/pointer-section conflict rules differ before OpenMP 5.0, so refactors in mapping analysis can easily perturb old-version behavior.
- The test mixes parser, semantic, and warning checks, which can make failure triage noisy.

Study notes:
- The most instructive clusters are the `map(k)` vs `map(k[:5])` conflicts and the modifier syntax cases; they reveal how Clang normalizes mapping expressions before enforcing rules.
- `-fno-openmp-extensions` matters: this file is asserting standard behavior, not permissive extension behavior.

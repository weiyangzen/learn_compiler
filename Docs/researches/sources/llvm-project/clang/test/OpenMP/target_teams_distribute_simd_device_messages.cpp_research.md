# Research: sources/llvm-project/clang/test/OpenMP/target_teams_distribute_simd_device_messages.cpp

Source group: `group-005965-c9ae7e3d6e5f`
Grouped report: `Docs/researches/groups/group-005965-c9ae7e3d6e5f_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_teams_distribute_simd_device_messages.cpp`
- Purpose: focused diagnostics test for the `device(...)` clause under OpenMP 5.2 on `target teams distribute simd`.
- Important symbols/configuration: `main` covers missing/empty parens, missing `)`, extra tokens, non-integral expressions, duplicate `device` clauses, type-name misuse, negative constants, and the special accepted values `omp_invalid_device` (`-2`) and `omp_initial_device` (`-1`).
- Dependencies: Clang `-verify` on both `-fopenmp` and `-fopenmp-simd`, with `-fopenmp-version=52`.
- Integration role: pins the clause’s semantic contract: expression must be integral or unscoped enum, and only non-negative values or the two reserved negative constants are allowed.
- Risks: minimal code, but diagnostic wording is standard-version-sensitive; acceptance of `-10u` depends on unsigned constant interpretation and is intentionally left as a valid non-negative value after usual conversion.
- Study notes: clean reference for `device` clause validation boundaries, especially the reserved negative device IDs that differ from ordinary “non-negative integer” rules.

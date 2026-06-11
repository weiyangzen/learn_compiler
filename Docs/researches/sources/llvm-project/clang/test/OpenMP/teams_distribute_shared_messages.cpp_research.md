# Research: sources/llvm-project/clang/test/OpenMP/teams_distribute_shared_messages.cpp

Source group: `group-006007-1ad4271c0c2a`
Grouped report: `Docs/researches/groups/group-006007-1ad4271c0c2a_research.md`

## `sources/llvm-project/clang/test/OpenMP/teams_distribute_shared_messages.cpp`
- Purpose: semantic test for `shared(...)` on plain `teams distribute`, mirroring the parallel-for-simd variant but targeting the simpler combined directive.
- Important symbols: same scaffolding as the simd/parallel-for version: incomplete `S1`, const objects/arrays, user-defined types `S4`/`S5`, threadprivate `h` and namespace alias `B::x`, local `i`, and reference `j`.
- Configuration/dependencies: `-verify` with `-fopenmp` and `-fopenmp-simd`; diagnostics only.
- Integration role: checks parser errors, valid variable naming, incomplete-type rejection, threadprivate rejection, and conflicts with `private`/`firstprivate` on `teams distribute`.
- Risks: duplicated intent across multiple sibling files makes inconsistencies easy; trailing duplicate `shared(i)` / `shared(j)` success cases at file end rely on exact no-diagnostic behavior.
- Study notes: compared with `private`/`reduction`, `shared` is permissive for const objects and arrays; the main semantic exclusions are non-variables, incomplete types, and variables already forced into a private-like data-sharing class.

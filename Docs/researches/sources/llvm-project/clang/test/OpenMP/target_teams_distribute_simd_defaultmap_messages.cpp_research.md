# Research: sources/llvm-project/clang/test/OpenMP/target_teams_distribute_simd_defaultmap_messages.cpp

Source group: `group-005965-c9ae7e3d6e5f`
Grouped report: `Docs/researches/groups/group-005965-c9ae7e3d6e5f_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_teams_distribute_simd_defaultmap_messages.cpp`
- Purpose: diagnostics coverage for `defaultmap` on this combined directive across OpenMP 4.5, 5.0, and 5.1 semantics.
- Important symbols/configuration: `tmain` and `main` repeat malformed forms such as missing parens, missing/extra `:`, omitted category, and malformed modifier/category pairs. Verification prefixes `expected`, `omp45`, `omp5`, `omp51` encode version-specific accepted keywords.
- Dependencies: Clang version-gated OpenMP parsing; `-verify` with multiple verification namespaces.
- Integration role: ensures the parser/enforcer tracks standard evolution: OpenMP 4.5 only accepts `tofrom:scalar`, 5.0 adds more map kinds, and 5.1 adds `present` plus `aggregate`/`pointer` categories.
- Risks: tightly coupled to diagnostic wording and standard-version tables; because the same bad forms are repeated in template and non-template code, edits must stay synchronized.
- Study notes: useful compact map of how `defaultmap` grammar changed between 4.5, 5.0, and 5.1, especially the transition from scalar-only 4.5 handling to richer category support.

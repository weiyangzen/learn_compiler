# Research: sources/llvm-project/clang/test/OpenMP/target_teams_shared_messages.cpp

Source group: `group-005976-3684bba96d6f`
Grouped report: `Docs/researches/groups/group-005976-3684bba96d6f_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_teams_shared_messages.cpp`
- Purpose: basic Sema coverage for `shared` on `target teams`, mostly mirroring private/shared interaction rules and malformed syntax handling.
- Important symbols/configuration: minimal `// RUN:` pair for `-fopenmp` and `-fopenmp-simd`; uses incomplete type `S1`, threadprivate globals `h` and `B::x`, const objects/arrays, references, and class objects to show what may be listed as shared.
- Dependencies: relies on OpenMP data-sharing classification, parser diagnostics, and C++ name/type validity.
- Integration role: serves as the small shared-clause counterpart to the much larger private/reduction/map tests, ensuring basic shared-list semantics stay correct and explicit-share conflicts are diagnosed.
- Risks: lighter than other files, but still sensitive to wording for “expected variable name” and conflict notes like `private variable cannot be shared`.
- Study notes: unlike `private`, const objects and arrays are accepted as shared; the main rejection cases are malformed expressions, non-values, threadprivate variables, and conflicts with earlier `private`/`firstprivate` clauses.

# Research: sources/llvm-project/clang/test/OpenMP/target_teams_firstprivate_messages.cpp

Source group: `group-005969-99da4dd253fb`
Grouped report: `Docs/researches/groups/group-005969-99da4dd253fb_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_teams_firstprivate_messages.cpp`
- Purpose: semantic/diagnostic test for `firstprivate(...)` on `target teams`, including allocator-clause interaction.
- Important symbols/configuration: allocator handle declarations, `xxx()` for uninitialized-warning propagation, class/type matrix (`S1`..`S5`), threadprivate globals, and `main()` cases for malformed clauses, incomplete types, constructors/accessibility, arrays, statics, threadprivate vars, and conflicts with `private`.
- Dependencies: `-verify` only; tests both normal OpenMP and `-fopenmp-simd`. Uses `allocate(...)` and `uses_allocators(...)` to trigger thread-trait warning behavior.
- Integration role: checks firstprivate copying requirements, constructor accessibility, clause grammar, and interaction with OpenMP data-sharing classification on target teams constructs.
- Risks: constructor-access diagnostics are sensitive to C++ access-control wording. The allocator warning case is subtle and tied to OpenMP memory-space semantics, not just clause parsing.
- Study notes: unlike `reduction`, `firstprivate` allows const objects and statics if copy construction is valid. The test clearly separates “not a variable”, “incomplete type”, “private copy ctor”, and “threadprivate cannot be firstprivate”.

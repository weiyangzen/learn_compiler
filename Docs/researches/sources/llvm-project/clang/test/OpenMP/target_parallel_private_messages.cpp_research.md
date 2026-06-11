# Research: sources/llvm-project/clang/test/OpenMP/target_parallel_private_messages.cpp

Source group: `group-005940-43c13c4ee84b`
Grouped report: `Docs/researches/groups/group-005940-43c13c4ee84b_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_parallel_private_messages.cpp`
- Purpose: semantic validation for `#pragma omp target parallel private(...)`, mostly negative cases around clause syntax and data-sharing legality.
- Important symbols/configuration: uses incomplete `S1`, const globals, threadprivate vars, private constructors in `S4`/`S5`, references, arrays, `allocate(...)`, and a function template `foomain` to force duplicate diagnostics in instantiated code.
- Dependencies/integration: relies on Clang `-verify` comments, OpenMP allocator predefined handles, and interaction rules between `private`, `shared`, `firstprivate`, `threadprivate`, and `target parallel`.
- Risks/study notes: dense expected-note choreography makes this fragile; the useful study angle is the matrix of what makes a variable non-privatizable on target parallel: incomplete type, constness, threadprivate storage, inaccessible constructors, or conflicting data-sharing clauses.

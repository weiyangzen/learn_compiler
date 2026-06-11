# Research: sources/llvm-project/clang/test/OpenMP/task_shared_messages.cpp

Source group: `group-005980-d945de2391bf`
Grouped report: `Docs/researches/groups/group-005980-d945de2391bf_research.md`

## `sources/llvm-project/clang/test/OpenMP/task_shared_messages.cpp`
- Purpose: Sema diagnostics for `task shared(...)`, mainly parser coverage and illegal shared references to threadprivate/thread-local or conflicting private/firstprivate vars.
- Important configuration: simple dual run for `-fopenmp` and `-fopenmp-simd`.
- Symbols/dependencies: incomplete `S1`, const objects/arrays, classes `S2`-`S5`, threadprivate `h` and `A::x`, plus `parallel private/firstprivate` contexts for conflict testing.
- Integration role: covers the least restrictive data-sharing clause and its remaining constraints, especially cross-region sharing-state conflicts.
- Risks/study notes: smaller than private/firstprivate tests because most objects are shareable; good baseline when reasoning about predetermined shared behavior.

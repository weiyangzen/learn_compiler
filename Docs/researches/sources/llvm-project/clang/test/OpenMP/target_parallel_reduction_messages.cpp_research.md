# Research: sources/llvm-project/clang/test/OpenMP/target_parallel_reduction_messages.cpp

Source group: `group-005940-43c13c4ee84b`
Grouped report: `Docs/researches/groups/group-005940-43c13c4ee84b_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_parallel_reduction_messages.cpp`
- Purpose: comprehensive semantic test for `target parallel reduction(...)` across OpenMP 4.5, 5.0, 5.2, and 6.0, plus `-fopenmp-simd`.
- Important symbols/configuration: mixes arithmetic, user-defined types, overloaded operators, const/reference cases, threadprivate symbols, array references, `min/max`, deprecated `-` reductions, `task` modifier misuse, and template instantiations via `tmain<T>`.
- Dependencies/integration: relies on `-verify` with version-specific prefixes and on OpenMP runtime concepts like `uses_allocators`; the file probes both language rules and spec-version drift.
- Risks/study notes: high-maintenance because one pragma often expects multiple errors and warnings that differ by version; the main study value is the reduction eligibility matrix: operator availability/access, arithmetic restrictions for `min/max`, non-const requirement, same-object-across-threads rule, and threadprivate exclusion.

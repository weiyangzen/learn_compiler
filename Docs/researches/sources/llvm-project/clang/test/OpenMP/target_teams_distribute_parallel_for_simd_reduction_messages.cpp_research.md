# Research: sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_simd_reduction_messages.cpp

Source group: `group-005962-3c631a79af9a`
Grouped report: `Docs/researches/groups/group-005962-3c631a79af9a_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_simd_reduction_messages.cpp`
- Purpose: Exhaustive negative Sema test for `reduction(...)` on the composite directive, across OpenMP 4.5, 5.1, 5.2, and 6.0, including `-fopenmp` and `-fopenmp-simd`.
- Important symbols/config: `#pragma omp requires dynamic_allocators` enables allocator-related cases. The file defines many fixtures (`S1`-`S6`, globals `a`-`o`, `threadprivate(h)`, namespace alias `B::x`) to trigger incomplete-type, const, operator accessibility, copy/assignment, threadprivate, reference-identity, and arithmetic-type diagnostics. `xxx()` separately checks uninitialized-variable warnings inside reduction clauses.
- Dependencies: OpenMP reduction parser/Sema, versioned operator set rules, user-defined operator lookup, reference/object identity analysis, constructor/copy semantics, allocator warnings, and template instantiation diagnostics.
- Integration role: Pins down syntax errors, invalid reduction identifiers, deprecated `-` handling in 5.2+, const/shared/threadprivate prohibitions, private-operator access failures, illegal reference reductions, duplicate reductions, and invalid `task` modifier use on simd/worksharing constructs.
- Risks: Very sensitive to exact diagnostic wording and version-specific rule text. Many tests rely on subtle C++ overload and access-control behavior, so unrelated Sema changes can break expectations.
- Study notes: OpenMP 6.0 intentionally drops `-` from the builtin reduction-identifier list in diagnostics; `reduction(+ : o)` fails via missing viable assignment after implicit conversion; `allocate(omp_thread_mem_alloc: fl) reduction(+ : fl)` checks only the allocator warning, not reduction legality.

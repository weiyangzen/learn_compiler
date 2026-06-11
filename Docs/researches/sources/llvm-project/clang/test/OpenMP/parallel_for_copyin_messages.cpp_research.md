# Research: sources/llvm-project/clang/test/OpenMP/parallel_for_copyin_messages.cpp

Source group: `group-005895-e4df70b3fa66`
Grouped report: `Docs/researches/groups/group-005895-e4df70b3fa66_research.md`

## `sources/llvm-project/clang/test/OpenMP/parallel_for_copyin_messages.cpp`
Purpose: semantic diagnostics for `copyin(...)` on `parallel for`, especially threadprivate eligibility and assignability.

Important symbols/configuration: threadprivate globals `h`, `k`, `l`, `m`, namespace variable `A::x`, static template member `ST<int>::s`, and classes `S2`..`S5` with differing assignment accessibility. `copyin(l)` and `copyin(m)` probe private `operator=` access; `copyin(i)` and `copyin(ST<int>::s, B::x)` probe non-threadprivate rejection.

Dependencies/integration: exercises OpenMP data-sharing analysis, `threadprivate` lookup across namespaces, and C++ access checking during implicit copyin assignment.

Risks/study notes: this is mostly semantic, not parser-heavy. The namespace alias case (`B::x`) is useful for studying name lookup versus storage-class eligibility.

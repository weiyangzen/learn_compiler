# Research: sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_private_messages.cpp

Source group: `group-005954-e9adb40597ef`
Grouped report: `Docs/researches/groups/group-005954-e9adb40597ef_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_private_messages.cpp`
- Purpose: negative semantic/parser test for `#pragma omp target teams distribute parallel for private(...)`, validated with `-verify` under both `-fopenmp` and `-fopenmp-simd`.
- Important symbols/config: synthetic types and globals are chosen to trigger specific `private` failures: incomplete `S1`, `const` objects `b/c/d/f/ca/da`, static shared `S2::S2s`, classes `S4`/`S5` with inaccessible default constructors, threadprivate `h`, and reference `j` paired with `allocate(omp_thread_mem_alloc: j)`.
- Dependencies: relies on Clang verify comments and OpenMP allocator identifiers; no runtime execution. Diagnostics depend on OpenMP clause parsing plus C++ access/type rules.
- Integration role: covers clause parsing recovery, duplicate data-sharing conflicts (`firstprivate(i), private(i)`), shared-vs-private classification, allocator validation, and nesting behavior inside surrounding `distribute` regions.
- Risks: brittle expected text around constructor-access wording, `const` handling, and allocator diagnostics; small semantic changes in OpenMP data-sharing rules could invalidate many adjacent expectations.
- Study notes: the useful patterns are “bad syntax”, “bad list item category”, and “bad interaction with another clause”. `ba` is a notable allowed case because `S2` has a mutable field, while `ca`/`da` remain rejected.

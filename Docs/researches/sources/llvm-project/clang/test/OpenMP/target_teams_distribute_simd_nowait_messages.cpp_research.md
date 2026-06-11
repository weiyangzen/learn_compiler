# Research: sources/llvm-project/clang/test/OpenMP/target_teams_distribute_simd_nowait_messages.cpp

Source group: `group-005968-91a16b1e7661`
Grouped report: `Docs/researches/groups/group-005968-91a16b1e7661_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_teams_distribute_simd_nowait_messages.cpp`
- Purpose: version-specific diagnostic test for `nowait` usage on `target teams distribute simd`, especially the change in how parenthesized `nowait(...)` is treated by newer OpenMP parsing.
- Important configuration: eight `// RUN:` lines span OpenMP 4.5, 5.1, 5.2, and 6.0 under both `-fopenmp` and `-fopenmp-simd`; expected tags split behavior into `omp-52-and-earlier` vs `omp-60-and-later`.
- Important symbols: only `foo()` and `main()` are needed; `main()` enumerates malformed `nowait` spellings combined with `device`.
- Dependencies: Clang parser/version logic only; no runtime or codegen expectations.
- Integration role: locks in compatibility behavior for legacy “extra tokens ignored” parsing while asserting stricter OpenMP 6.0 diagnostics for parenthesized `nowait` arguments and invalid expressions.
- Risks: this test is tightly coupled to evolving standard interpretation; if parsing is intentionally unified across versions, many expectations will flip at once.
- Study notes: the file is narrow but important because clause syntax migrations are easy to regress when parser recovery is refactored.

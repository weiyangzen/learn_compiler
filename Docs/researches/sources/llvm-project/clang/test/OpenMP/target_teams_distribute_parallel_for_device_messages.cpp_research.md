# Research: sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_device_messages.cpp

Source group: `group-005949-8c9c21cb8e68`
Grouped report: `Docs/researches/groups/group-005949-8c9c21cb8e68_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_device_messages.cpp`
- Purpose: diagnostic coverage for the `device` clause under OpenMP 5.2.
- Important symbols/configuration: simple `main(argc, argv)` with locals `i` and `z`, plus helpers `foo()`, `foobool()`, and forward-declared `S1`.
- Dependencies: Clang `-verify`, `-fopenmp`/`-fopenmp-simd`, fixed target triple `x86_64-apple-macos10.7.0`, and OpenMP 5.2.
- Integration role: checks syntax, duplicate `device` clauses, type checking, invalid negatives, and the special accepted sentinel values `-1` and `-2`.
- Risks: exact diagnostic wording for the sentinel exceptions is part of the contract here. The `-10u` case implicitly relies on unsigned typing rather than explicit range diagnostics.
- Study notes: the file cleanly separates type errors from value-range errors; the allowed `-1/-2` cases are the main semantic edge cases.

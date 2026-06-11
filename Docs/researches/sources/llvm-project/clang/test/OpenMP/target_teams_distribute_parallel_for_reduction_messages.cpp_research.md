# Research: sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_reduction_messages.cpp

Source group: `group-005954-e9adb40597ef`
Grouped report: `Docs/researches/groups/group-005954-e9adb40597ef_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_reduction_messages.cpp`
- Purpose: exhaustive negative semantic test for `reduction(...)` on this directive across OpenMP 4.5, 5.0, 5.2, and 6.0, under both `-fopenmp` and `-fopenmp-simd`.
- Important symbols/config: rich test fixture intentionally spans incomplete type `S1`, operator accessibility in `S2`, overloaded arithmetic in `S3`, inaccessible constructors in `S4/S5`, assignment failure in `S6`, threadprivate variables `h` and `A::x`, references/array elements (`j/q/r/p`), plus allocator-related diagnostics. Version-specific expectations include deprecation of `-` in 5.2 and its rejection wording in 6.0.
- Dependencies: Clang verify comments, multiple `-fopenmp-version` modes, C++98/C++11 variants, and declared OpenMP allocator handles.
- Integration role: stress-tests parser recovery, reduction-identifier validation, list-item legality, const/shared/threadprivate restrictions, overloaded operator viability, “same object in all threads” checks, duplicate reduction entries, and spec-version evolution.
- Risks: this is one of the more brittle semantic suites because it couples OpenMP rules with C++ overload resolution, access control, reference aliasing, and changing spec text. A single diagnostic wording change can break many runs.
- Study notes: the template `tmain(T)` is important because it replays the same rules for both `int` and `float`, which is why some expectations mention arithmetic-type differences and operator validity per instantiated type.

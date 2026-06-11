# Research: sources/llvm-project/clang/test/OpenMP/parallel_master_taskloop_simd_reduction_messages.cpp

Source group: `group-005905-b293c461b053`
Grouped report: `Docs/researches/groups/group-005905-b293c461b053_research.md`

## `sources/llvm-project/clang/test/OpenMP/parallel_master_taskloop_simd_reduction_messages.cpp`
- Purpose: diagnostics coverage for `reduction(...)` on `parallel master taskloop simd` across OpenMP 4.5, 5.1, 5.2, and 6.0.
- Important symbols/configuration: uses many types (`S1`-`S7`, `S2::S2s`, threadprivate `h`, namespace alias `B::x`, references `j/p/r/q`, static `m`) to provoke reduction legality checks. Versioned `expected` prefixes distinguish behavior changes, notably deprecation/removal of `-` and restrictions on `task` modifier usage.
- Dependencies: pure parser/sema `-verify` test under both `-fopenmp` and `-fopenmp-simd`. Depends on version-specific clause rules and operator availability.
- Integration role: stress-tests reduction identifier parsing, operand category checks, const/shared/threadprivate exclusions, overloaded operator accessibility, object identity across threads, duplicate appearance rules, and incompatibility with `nogroup`.
- Risks: high maintenance because a single OpenMP spec wording or diagnostic tweak can affect many lines. Template instantiations for `int` and `float` intentionally broaden coverage but also increase note/error coupling.
- Study notes: the most important split is between “parse errors”, “type/operator legality”, and “same object in all threads” checks; the file also captures OpenMP version drift better than most single-clause tests.

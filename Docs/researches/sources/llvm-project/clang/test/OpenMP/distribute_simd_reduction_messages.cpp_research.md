# Research: sources/llvm-project/clang/test/OpenMP/distribute_simd_reduction_messages.cpp

Source group: `group-005867-c8158abc542a`
Grouped report: `Docs/researches/groups/group-005867-c8158abc542a_research.md`

## `sources/llvm-project/clang/test/OpenMP/distribute_simd_reduction_messages.cpp`
- Purpose: semantic/diagnostic coverage for `distribute simd reduction` across OpenMP 4.5, 5.0, 5.2, and 6.0, under both `-fopenmp` and `-fopenmp-simd`.
- Important symbols/configuration: extensive negative cases in `tmain<T>()` and `main()`, custom types `S1`-`S6`, threadprivate globals `h`, `A::x`, version-tagged expectations (`omp45`, `omp50`, `omp52`, `omp60`), and clause forms like `reduction(task, +: fl)`.
- Dependencies: parser/sema for clause syntax, overload resolution/access control, type traits for “trivially copyable” mapping warnings, OpenMP version gates, and expected-warning/expected-error verification.
- Integration role: pins down front-end behavior for invalid reduction identifiers, const/shared/threadprivate reductions, reference aliasing rules, duplicate entries, deprecated `-` reduction behavior, and interaction with `allocate`.
- Risks: expectation density is high; wording changes in diagnostics, version policy changes, or new reduction rules can require broad updates. Template instantiations deliberately multiply coverage and can obscure which case triggered a failure.
- Study notes: this is a good map of Clang’s reduction legality rules. The OpenMP 6.0 difference removing `-` from builtin identifiers is explicitly encoded here.

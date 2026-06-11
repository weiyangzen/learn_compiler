# Research: sources/llvm-project/clang/test/OpenMP/teams_distribute_parallel_for_firstprivate_messages.cpp

Source group: `group-005993-a139a9f4647e`
Grouped report: `Docs/researches/groups/group-005993-a139a9f4647e_research.md`

## `sources/llvm-project/clang/test/OpenMP/teams_distribute_parallel_for_firstprivate_messages.cpp`
- Purpose: semantic diagnostics test for `firstprivate` on `target teams distribute parallel for`, run under `-fopenmp` and `-fopenmp-simd` with `-verify`.
- Important symbols: forward-declared `S1` and `extern S1 a`; `S2`, `S3`, `S4`, `S5`, `S6` model different copyability/constructor properties; `h` is marked `#pragma omp threadprivate`; `xxx()` isolates the uninitialized-variable warning case for `fp`.
- Configuration/coverage: bad clause syntax (`firstprivate` without `(`, empty list, missing `)`), non-variable expressions, interaction with malformed `allocate(...)` clauses, incomplete types, const objects/arrays with unavailable copy construction, arrays, static data members (`S2::S2s`, `S2::S2sc`), references, threadprivate variables, and conflicts with `private`/`lastprivate`.
- Dependencies: Clang’s OpenMP semantic analysis plus normal C++ type system checks such as copy constructor viability, incomplete type rules, const/reference behavior, and uninitialized-use warnings.
- Integration role: locks down front-end diagnostics for legality of `firstprivate` items in a combined directive, especially where OpenMP rules overlap with C++ object semantics.
- Risks/study notes: many expected diagnostics come from ordinary C++ overload resolution rather than OpenMP-specific code, so changes in constructor-selection or note wording can affect the test. The `i` loop variable cases are especially important: they distinguish regular firstprivate use from the forbidden case where the associated loop iteration variable is predetermined `private`.

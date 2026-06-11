# Research: sources/llvm-project/clang/test/OpenMP/distribute_parallel_for_shared_messages.cpp

Source group: `group-005857-5678e4698818`
Grouped report: `Docs/researches/groups/group-005857-5678e4698818_research.md`

## `sources/llvm-project/clang/test/OpenMP/distribute_parallel_for_shared_messages.cpp`
- Purpose: Negative/acceptance test for `shared(...)` on `#pragma omp distribute parallel for`, again mirrored between a template and `main`.
- Important symbols/configuration: forward-declared `S1` and `extern S1 a`; object types `S2`–`S5`; threadprivate globals `h` and `A::x` (re-exported as `B::x`); template `tmain<T, S, N>`; reference alias `int &j = i`. `RUN:` uses `-verify`, `-Wno-openmp-mapping`, `-Wuninitialized`, and a raised error limit.
- Dependencies: OpenMP clause semantic analysis, especially data-sharing attribute rules and threadprivate bookkeeping.
- Integration role: Validates that `shared` accepts ordinary variables, references, arrays, and some class objects, while rejecting malformed lists, non-variables, incomplete types, threadprivate/thread-local variables, and conflicts with `private`/`firstprivate`.
- Risks: The test depends on exact interaction between C++ type completeness and OpenMP variable-list validation. Duplicated template/non-template coverage means changes must stay consistent in both code paths.
- Study notes: `shared(ba)`, `shared(ca)`, `shared(da)`, `shared(e, g)`, `shared(i)`, and `shared(j)` are the silent acceptance baselines. `shared(h, B::x)` checks the specific prohibition on threadprivate/thread-local variables. `private(i), shared(i)` and `firstprivate(i), shared(i)` lock in conflict diagnostics and attached notes.

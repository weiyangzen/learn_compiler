# Research: sources/llvm-project/clang/test/OpenMP/teams_distribute_parallel_for_simd_shared_messages.cpp

Source group: `group-006007-1ad4271c0c2a`
Grouped report: `Docs/researches/groups/group-006007-1ad4271c0c2a_research.md`

## `sources/llvm-project/clang/test/OpenMP/teams_distribute_parallel_for_simd_shared_messages.cpp`
- Purpose: negative/positive semantic test for `shared(...)` on `#pragma omp teams distribute parallel for simd` under both `-fopenmp` and `-fopenmp-simd`, always nested under `target`.
- Important symbols: forward-declared `S1`/`extern S1 a` exercise incomplete-type diagnostics; `S2`/`S3` differentiate const objects with and without mutable state; `S4`/`S5` probe constructor accessibility; `h` and `A::x` are `threadprivate`; `j` is a reference alias to `i`.
- Configuration/dependencies: relies on `-verify` comments and `-Wuninitialized`; no runtime checks, only parser/semantic diagnostics from Clang OpenMP front-end.
- Integration role: validates clause parsing (`shared`, missing parens, empty lists), list-item classification, conflicts with `private`/`firstprivate`, and rejection of thread-local/threadprivate variables on the combined `teams distribute parallel for simd` directive.
- Risks: highly coupled to exact diagnostic wording/counts; semantic expectations depend on Clang’s OpenMP data-sharing rules for combined directives.
- Study notes: successful cases show that plain locals, references, const arrays, and user-defined objects can still be named in `shared` when not excluded by stronger rules; errors center on non-variables, incomplete types, and prior privatization.

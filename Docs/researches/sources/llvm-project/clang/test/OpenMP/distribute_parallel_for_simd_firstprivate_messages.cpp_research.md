# Research: sources/llvm-project/clang/test/OpenMP/distribute_parallel_for_simd_firstprivate_messages.cpp

Source group: `group-005859-c7f329e6699a`
Grouped report: `Docs/researches/groups/group-005859-c7f329e6699a_research.md`

## `sources/llvm-project/clang/test/OpenMP/distribute_parallel_for_simd_firstprivate_messages.cpp`
Purpose: semantic and diagnostic regression test for `firstprivate` on `omp distribute parallel for simd`, covering syntax errors, invalid operands, copy-constructor accessibility, incomplete types, threadprivate variables, clause conflicts, and loop-variable restrictions.

Important symbols/configuration: `S1` through `S6` are small diagnostic fixtures. `S1` is incomplete, `S4`/`S5` have inaccessible copy constructors, `S6` has an inaccessible default constructor but public copy constructor, `h` and `A::x` are `threadprivate`, and `foomain<I,C>` plus `main()` provide template-instantiated and non-template coverage. `RUN:` lines use `-verify`, `-fopenmp` or `-fopenmp-simd`, `-Wno-openmp-mapping`, and `-Wuninitialized`.

Dependencies: depends on Clang’s `-verify` expected-error/expected-note machinery and exact warning families from semantic analysis. No runtime behavior is tested; everything is compile-time parsing/semantic validation.

Integration role: this file locks down user-facing diagnostics for the front end. It checks parsing of malformed `firstprivate(...)` and `allocate(...)` clauses, rejects expressions where variables are required, enforces type completeness and copyability, rejects `threadprivate`/`private`/`lastprivate` conflicts, and confirms the loop iteration variable is predetermined `linear` and therefore cannot also be `firstprivate`.

Risks: very sensitive to diagnostic wording, note locations, and note counts; template-instantiation notes make failures harder to interpret if surrounding diagnostics change; mixed `-fopenmp` and `-fopenmp-simd` coverage means front-end behavior must stay aligned across two modes.

Study notes: the useful grouping is by failure mode. Parser errors: missing parentheses/empty clause/trailing comma. Name resolution: type names, array subscripts, and expressions rejected where variables are required. Object semantics: incomplete types and inaccessible copy constructors. OpenMP rules: `threadprivate`, `private`, `lastprivate`, and loop-induction conflicts. There are also positive controls (`ba`, `ca`, `da`, `xa`, static data members, static local `si`) showing which firstprivate forms are intended to remain valid.

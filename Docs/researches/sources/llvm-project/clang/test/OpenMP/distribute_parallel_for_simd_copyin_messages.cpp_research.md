# Research: sources/llvm-project/clang/test/OpenMP/distribute_parallel_for_simd_copyin_messages.cpp

Source group: `group-005858-8a4829a3df9c`
Grouped report: `Docs/researches/groups/group-005858-8a4829a3df9c_research.md`

## `sources/llvm-project/clang/test/OpenMP/distribute_parallel_for_simd_copyin_messages.cpp`
Purpose: negative test coverage for the `copyin` clause on `#pragma omp distribute parallel for simd`. It checks syntax recovery and semantic restrictions, especially that `copyin` accepts only threadprivate variables with accessible copy-assignment.

Important symbols/configuration: `S2`/`S3` provide assignable classes, while `S4` and `S5` deliberately hide `operator=` privately to force access-control diagnostics. Globals `k`, `h`, `l`, `m` are marked `#pragma omp threadprivate(...)`; namespace `A::x` is threadprivate, and namespace `B` re-exports it via `using A::x` to test name lookup. `ST<T>::s` is a static template member intentionally not marked threadprivate. `tmain<T,S,N>` repeats the same matrix of failures under template instantiation so the test also checks note emission from instantiated contexts.

Dependencies: relies on OpenMP threadprivate semantics in Clang Sema, normal C++ access control, namespace aliasing/using-declaration lookup, and the `-verify` test harness. It is compiled under both `-fopenmp` and `-fopenmp-simd`.

Integration role: guards semantic analysis for `copyin` on a combined worksharing/SIMD directive. It confirms that the front-end rejects expressions, non-threadprivate locals/statics, type names, and threadprivate variables whose copy assignment is inaccessible.

Risks: access-control diagnostic counts are version-sensitive because some cases expect two or three identical errors due to how the clause is checked internally. Any change in threadprivate handling for namespace aliases or static data members could also invalidate expectations.

Study notes: the meaningful distinction is not just “is this a variable,” but “is this exactly a threadprivate variable with usable assignment semantics.” `B::x` is especially useful for understanding whether threadprivate identity survives a `using` declaration.

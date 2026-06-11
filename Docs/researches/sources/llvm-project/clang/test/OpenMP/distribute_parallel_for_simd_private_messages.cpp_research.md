# Research: sources/llvm-project/clang/test/OpenMP/distribute_parallel_for_simd_private_messages.cpp

Source group: `group-005862-3a380b6856a9`
Grouped report: `Docs/researches/groups/group-005862-3a380b6856a9_research.md`

## `sources/llvm-project/clang/test/OpenMP/distribute_parallel_for_simd_private_messages.cpp`
Purpose: diagnostic coverage for the `private` clause on `distribute parallel for simd`, spanning syntax errors, invalid private items, incomplete types, threadprivate restrictions, class-member forms, private constructors, and template/inheritance edge cases.

Important symbols/configuration: `S1`/`a` drive incomplete-type errors; `S2`, `S3`, `S4`, `S5`, `S6<T>`, and `S7<T>` probe const objects, private constructors, member expressions, assignment operators, and inherited members. `h` and namespace alias `B::x` are `threadprivate`. `omp_default_mem_alloc` and the malformed `allocate(...)` variants test clause parsing alongside `private(...)`. `foomain<I,C>` reproduces most cases in a template context; `main()` instantiates concrete cases and records instantiation notes.

Dependencies/integration role: parser/Sema regression coverage for combined OpenMP directives under both `-fopenmp` and `-fopenmp-simd`, with extra interaction checks against `target`, `teams`, nested `parallel`, and class semantics.

Risks: this file is intentionally dense and sensitive to diagnostic wording/order. Several tests rely on access control, current-class-member rules, and template instantiation notes; those are easy to perturb during refactors. It also contains a warning about non-trivially-copyable `S5` mapping inside `target`, so mapping diagnostics can affect it indirectly.

Study notes: the main semantic boundaries are “must name a variable or current-class data member,” “cannot privatize threadprivate/thread-local state,” and “privatization of class types requires accessible construction.” The `private(this->a)` and `private(T::a)` cases show which member forms are accepted, while `private(s.a)` and `private(s.T::a)` are explicitly rejected.

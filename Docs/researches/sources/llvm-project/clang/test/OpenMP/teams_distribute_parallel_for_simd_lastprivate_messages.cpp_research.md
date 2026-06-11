# Research: sources/llvm-project/clang/test/OpenMP/teams_distribute_parallel_for_simd_lastprivate_messages.cpp

Source group: `group-006003-f7bf96d33c59`
Grouped report: `Docs/researches/groups/group-006003-f7bf96d33c59_research.md`

## `sources/llvm-project/clang/test/OpenMP/teams_distribute_parallel_for_simd_lastprivate_messages.cpp`
Purpose: negative/positive Clang `-verify` test for `#pragma omp target` + `teams distribute parallel for simd` with `lastprivate`, covering parser errors, semantic restrictions, and OpenMP 4.5 vs 5.1 behavior.

Important symbols/configuration:
- `RUN:` lines exercise both `-fopenmp` and `-fopenmp-simd`, with version splits `omp45` and `omp51`.
- Helper types encode specific semantic failures: incomplete `S1`, mutable-vs-const `S2`, private assignment in `S3`, private constructors in `S4`/`S5`/`S6`.
- `h` and `A::x` are `threadprivate`, used to verify rejection in `lastprivate`.
- `foomain<I, C>` forces template-instantiation diagnostics; `main` covers non-template cases.
- Clause combinations test conflicts with `private`, `firstprivate`, `allocate`, `conditional:` modifier parsing, and references like `int &j = i`.

Dependencies:
- Relies on Clang’s OpenMP parser/sema, `-verify` expected diagnostics, and target-region lowering rules for data-sharing semantics.
- Uses `omp_default_mem_alloc` only as a parsed identifier in malformed `allocate` clauses.

Integration role:
- Regression coverage for `lastprivate` handling on the composite OpenMP directive, especially data-sharing classification and object-type legality.

Risks:
- Highly coupled to exact diagnostic wording and note placement.
- Template and version-tagged expectations can drift if OpenMP semantic rules or wording change.

Study notes:
- Good map of what Clang considers non-lastprivate-eligible: incomplete types, threadprivate vars, shared statics, const objects without writable state, and types lacking accessible copy/assignment paths.
- Also documents that loop vars are already predetermined in some contexts, so combining clauses can trigger conflict diagnostics.

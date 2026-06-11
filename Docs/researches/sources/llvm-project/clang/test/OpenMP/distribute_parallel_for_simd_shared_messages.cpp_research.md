# Research: sources/llvm-project/clang/test/OpenMP/distribute_parallel_for_simd_shared_messages.cpp

Source group: `group-005863-e8440cdcb045`
Grouped report: `Docs/researches/groups/group-005863-e8440cdcb045_research.md`

## `sources/llvm-project/clang/test/OpenMP/distribute_parallel_for_simd_shared_messages.cpp`
- Purpose: diagnostic test for `shared(...)` on `distribute parallel for simd` inside `target` + `teams`.
- Important symbols: incomplete `S1`, non-trivially copyable `S2`/`S3`, constructor-restricted `S4`/`S5`, globals `a/b/ba/c/ca/f`, `threadprivate(h)` and namespace alias `B::x`, plus mirrored `tmain<T,S,N>` and `main`.
- Coverage: syntax errors, invalid list expressions, incomplete types, non-variable expressions, threadprivate variables rejected in `shared`, and conflicts with `private(i)` / `firstprivate(i)`.
- Notable diagnostics: some cases are warnings, not errors, because target-sharing of `const S2`, `const S3`, arrays `ba`/`ca`, or objects `e`/`g` is allowed syntactically but not guaranteed to map correctly due to non-trivial copyability.
- Integration role: tests data-sharing analysis plus target-mapping warnings on a combined offload/worksharing/simd directive, which is broader than a plain `shared` clause test.
- Risks: warnings depend on Clang’s “trivially copyable / guaranteed to be mapped correctly” logic; any target-mapping rule adjustment will alter this file.
- Study notes: this file is a good example of OpenMP clauses that remain semantically legal while still warning because of offload ABI/mapping concerns.

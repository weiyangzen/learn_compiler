# Research: sources/llvm-project/clang/test/OpenMP/teams_distribute_parallel_for_simd_proc_bind_messages.cpp

Source group: `group-006005-64dc2d82cb57`
Grouped report: `Docs/researches/groups/group-006005-64dc2d82cb57_research.md`

## `sources/llvm-project/clang/test/OpenMP/teams_distribute_parallel_for_simd_proc_bind_messages.cpp`
- Purpose: Frontend diagnostics test for `proc_bind(...)` syntax and allowed values on `teams distribute parallel for simd`, with OpenMP 5.0 vs 5.1 expectation splits.
- Important symbols/configuration: templated `tmain<T,S,N>` and non-template `main()` duplicate the same cases; `omp50` vs `omp51` verifier prefixes distinguish accepted keywords; valid cases use `master` and `spread`; invalid cases cover missing parentheses, empty clauses, duplicate `proc_bind`, and unknown value `x`.
- Dependencies: Clang OpenMP parser/semantic checks plus version-gated clause validation. The `RUN` matrix explicitly varies `-fopenmp` vs `-fopenmp-simd` and `-fopenmp-version=50`.
- Integration role: Guards user-facing diagnostics for clause parsing and enforces the OpenMP version contract: OpenMP 5.0 accepts `master|close|spread`, while 5.1 additionally mentions `primary` in the expected-value set.
- Risks: Mostly diagnostic brittleness. Since template and non-template copies intentionally mirror each other, parser or wording changes can require touching many annotations. The versioned verifier prefixes also make failures easy if defaults or accepted keyword sets change.
- Study notes: This file captures policy more than lowering: it documents that `proc_bind` is a single-use clause on this directive, its accepted enum set is version-sensitive, and the same semantic rules apply identically in template and non-template contexts.

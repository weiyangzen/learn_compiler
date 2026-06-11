# Research: sources/llvm-project/clang/test/OpenMP/teams_distribute_parallel_for_thread_limit_messages.cpp

Source group: `group-006007-1ad4271c0c2a`
Grouped report: `Docs/researches/groups/group-006007-1ad4271c0c2a_research.md`

## `sources/llvm-project/clang/test/OpenMP/teams_distribute_parallel_for_thread_limit_messages.cpp`
- Purpose: same `thread_limit(...)` diagnostic matrix as above, but for `#pragma omp teams distribute parallel for` without `simd`.
- Important symbols: identical template scaffold `tmain<T,C>` and main-function cases make this a near-paired regression file against the simd variant.
- Configuration/dependencies: C++11 with `-fopenmp` and `-fopenmp-simd`; all checks are `-verify` diagnostics.
- Integration role: guards directive-specific wording and semantics for the non-simd combined construct, especially duplicate-clause rejection and expression-type validation.
- Risks: near-duplication with the simd version means semantic drift between the two files is possible if one is updated without the other.
- Study notes: useful for comparing diagnostic strings that mention `'#pragma omp teams distribute parallel for'` versus the simd form.

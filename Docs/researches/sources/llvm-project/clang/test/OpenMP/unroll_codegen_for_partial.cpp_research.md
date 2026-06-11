# Research: sources/llvm-project/clang/test/OpenMP/unroll_codegen_for_partial.cpp

Source group: `group-006017-1da0ca39465b`
Grouped report: `Docs/researches/groups/group-006017-1da0ca39465b_research.md`

## `sources/llvm-project/clang/test/OpenMP/unroll_codegen_for_partial.cpp`
- Purpose: IR regression for `#pragma omp for` immediately followed by `#pragma omp unroll partial` on a single loop.
- Important symbols/configuration: worksharing uses `__kmpc_for_static_init_4u`; unrolling is materialized as chunked IVs (`DOTUNROLLED_IV_I*`, `DOTUNROLL_INNER_IV_I`) with implicit factor `2`, and loop metadata records only `unroll.count = 2`.
- Integration role: checks that OpenMP worksharing happens over unrolled chunks rather than original iterations; risk is fencepost errors in the inner guard `(chunk start + 2)` vs. original trip count. Study note: unlike explicit-factor tests, the default partial form does not attach `unroll.enable` metadata here because Clang has already structurally expanded the chunked loop.

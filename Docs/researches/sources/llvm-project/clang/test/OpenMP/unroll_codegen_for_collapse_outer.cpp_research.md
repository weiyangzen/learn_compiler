# Research: sources/llvm-project/clang/test/OpenMP/unroll_codegen_for_collapse_outer.cpp

Source group: `group-006017-1da0ca39465b`
Grouped report: `Docs/researches/groups/group-006017-1da0ca39465b_research.md`

## `sources/llvm-project/clang/test/OpenMP/unroll_codegen_for_collapse_outer.cpp`
- Purpose: IR test for `omp for collapse(2)` where the inner loop carries `#pragma omp unroll partial`.
- Important symbols/configuration: flattened worksharing iteration space is scheduled with `__kmpc_for_static_init_8`, while the inner collapsed dimension is represented via `DOTUNROLLED_IV_J*` and `DOTUNROLL_INNER_IV_J`; loop metadata records unroll count `2`.
- Integration role: validates interaction between OpenMP collapse lowering and partial-unroll expansion of the inner logical dimension; risk is wrong reconstruction of `(i,j)` from flattened IVs. Study note: this file is the clearest example of collapse math interleaving with unroll chunking.

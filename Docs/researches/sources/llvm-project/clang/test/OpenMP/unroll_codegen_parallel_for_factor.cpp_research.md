# Research: sources/llvm-project/clang/test/OpenMP/unroll_codegen_parallel_for_factor.cpp

Source group: `group-006017-1da0ca39465b`
Grouped report: `Docs/researches/groups/group-006017-1da0ca39465b_research.md`

## `sources/llvm-project/clang/test/OpenMP/unroll_codegen_parallel_for_factor.cpp`
- Purpose: IR regression for `parallel for` combined with explicit-factor `unroll partial(7)`.
- Important symbols/configuration: outer `func` forks with `__kmpc_fork_call`; outlined worker performs `__kmpc_for_static_init_4u`, computes chunk count from the logical iteration count, and iterates with `DOTUNROLLED_IV_I*`/`DOTUNROLL_INNER_IV_I`; loop metadata records unroll count `7`.
- Integration role: validates that unroll transformation survives outlining into the OpenMP worker and uses shared parameter captures correctly; risk is mismatch between parent argument capture and worker-side trip-count math. Study note: this is the parallel analogue of `unroll_codegen_for_partial.cpp`, but with an explicit factor and outlined context.

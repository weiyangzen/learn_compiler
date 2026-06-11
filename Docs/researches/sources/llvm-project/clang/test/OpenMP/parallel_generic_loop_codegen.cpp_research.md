# Research: sources/llvm-project/clang/test/OpenMP/parallel_generic_loop_codegen.cpp

Source group: `group-005897-d6dd242b206a`
Grouped report: `Docs/researches/groups/group-005897-d6dd242b206a_research.md`

## `sources/llvm-project/clang/test/OpenMP/parallel_generic_loop_codegen.cpp`
Purpose: IR/codegen regression for `#pragma omp parallel loop`, including OpenMP 6.0-only `num_threads(strict: ...)`, `severity(fatal)`, `message("msg")`, `allocate(x)`, `private(x)`, and `collapse(2)`. Important symbols are `foo`, the outlined worker `_Z3foov.omp_outlined`, and runtime calls like `__kmpc_push_num_threads[_strict]`, `__kmpc_fork_call`, `__kmpc_alloc/free`, and `__kmpc_for_static_init_4`; the nested loops are flattened to a 0..4095 iteration space and then reconstructed into `i`/`j`. Integration role: validates Clang front-end lowering plus PCH round-trip stability; main risk is brittleness around exact IR shape, runtime entrypoint choice, and collapsed-loop linearization.

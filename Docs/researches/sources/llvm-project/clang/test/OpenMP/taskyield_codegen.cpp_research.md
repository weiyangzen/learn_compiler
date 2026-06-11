# Research: sources/llvm-project/clang/test/OpenMP/taskyield_codegen.cpp

Source group: `group-005984-0967e645b06a`
Grouped report: `Docs/researches/groups/group-005984-0967e645b06a_research.md`

## `sources/llvm-project/clang/test/OpenMP/taskyield_codegen.cpp`
- Purpose: codegen regression for `taskyield` emission in normal and IRBuilder OpenMP lowering.
- Important symbols/config: `main` and both template instantiations of `tmain<T>` must emit `__kmpc_global_thread_num` and `__kmpc_omp_taskyield(..., 0)`; `CHECK` also anchors the `ident_t` LLVM type used by runtime calls.
- Integration/risk/study notes: SIMD-only runs assert that taskyield is not lowered to runtime calls without full OpenMP; this is the runtime-side counterpart to the AST-print test.

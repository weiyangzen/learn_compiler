# Research: sources/llvm-project/clang/test/OpenMP/masked_codegen.cpp

Source group: `group-005878-ab94ddef3b78`
Grouped report: `Docs/researches/groups/group-005878-ab94ddef3b78_research.md`

## `sources/llvm-project/clang/test/OpenMP/masked_codegen.cpp`
Core codegen test for `omp masked`, including filter handling, exception paths, lambda capture contexts, nested `parallel` usage, and the IRBuilder vs non-IRBuilder lowering paths. Key runtime symbols are `__kmpc_global_thread_num`, `__kmpc_masked`, `__kmpc_end_masked`, and the emitted calls/invokes around `foo()`/`mayThrow()`, plus debug-location checks on Darwin. Its integration role is broad coverage of frontend lowering invariants; risk comes from tight control-flow and debug-info matching, especially around EH cleanup and IRBuilder finalize blocks.

# Research: sources/llvm-project/clang/test/OpenMP/parallel_shared_messages.cpp

Source group: `group-005907-21ae65c23a4b`
Grouped report: `Docs/researches/groups/group-005907-21ae65c23a4b_research.md`

## `sources/llvm-project/clang/test/OpenMP/parallel_shared_messages.cpp`
- Purpose: older/general `#pragma omp parallel shared(...)` diagnostic test, analogous to `parallel_sections_shared_messages.cpp` but for plain `parallel`.
- Important coverage: parse failures, valid/invalid shared operands, `threadprivate` rejection, conflicts with `private` and `firstprivate`, and nested `parallel` propagation with references.
- Integration/risk/study: provides baseline shared-clause behavior for plain `parallel`, useful when comparing clause semantics reused by `parallel sections`. Formatting is older/minimal, so failures here often indicate shared data-sharing logic regressions rather than region-specific ones.

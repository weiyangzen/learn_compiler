# Research: sources/llvm-project/clang/test/OpenMP/parallel_master_num_threads_messages.cpp

Source group: `group-005898-8b8437db78ed`
Grouped report: `Docs/researches/groups/group-005898-8b8437db78ed_research.md`

## `sources/llvm-project/clang/test/OpenMP/parallel_master_num_threads_messages.cpp`
- Purpose: diagnostics for `num_threads(...)` on `parallel master`.
- Important symbols: `tmain<T,S,N>`, `foobool`, `S1`, and `main`.
- Configuration: `-verify`, `-ferror-limit 100`, both modes.
- Dependencies/integration: validates parser behavior, integral/unscoped-enum type requirement, strictly positive integer enforcement, duplicate-clause rejection, and template-instantiation notes for dependent constants.
- Risks: some error lines intentionally combine parse failure with type failure, so diagnostic ordering matters.
- Study notes: this file is the `parallel master` counterpart to the taskloop scheduling-count tests, but here the semantic contract is purely thread-count selection.

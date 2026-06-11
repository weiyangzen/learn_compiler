# Research: sources/llvm-project/clang/test/OpenMP/parallel_masked_taskloop_simd_num_tasks_messages.cpp

Source group: `group-005898-8b8437db78ed`
Grouped report: `Docs/researches/groups/group-005898-8b8437db78ed_research.md`

## `sources/llvm-project/clang/test/OpenMP/parallel_masked_taskloop_simd_num_tasks_messages.cpp`
- Purpose: diagnostics for `num_tasks(...)`.
- Important symbols: `tmain<T,S>`, `foobool`, `S1`, and mirrored `main` tests.
- Configuration: `-verify`, `-ferror-limit 100`, both OpenMP modes.
- Dependencies/integration: validates parser recovery, expression/type checks, strictly positive integer enforcement, duplicate-clause rejection, and exclusivity with `grainsize`.
- Risks: similar to `grainsize`, with clause-order-dependent diagnostics.
- Study notes: together with the codegen/scheduling tests elsewhere, this anchors taskloop partitioning clause validation for this composite directive.

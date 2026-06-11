# Research: sources/llvm-project/clang/test/OpenMP/depend_iterator_bug.c

Source group: `group-005848-8e1c4e85fa6e`
Grouped report: `Docs/researches/groups/group-005848-8e1c4e85fa6e_research.md`

## `sources/llvm-project/clang/test/OpenMP/depend_iterator_bug.c`
- Purpose: codegen regression for `depend(iterator(...), ...)` expansion sizing in task dependencies.
- Important symbols/config: arrays `x`, `y`, `z`; functions cover single-clause multiple items, multiple clauses, multidimensional iterators, offset ranges, and 25-element cartesian expansion; checks `alloca` count and `__kmpc_omp_task_with_deps` dependency count.
- Dependencies/integration: LLVM IR emitted with optimizations disabled to keep allocation/counts visible.
- Risks/study notes: documents that iterator-expanded dependencies are flattened into a counted array of `kmp_depend_info`; useful for runtime ABI accounting bugs.

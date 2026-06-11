# Research: sources/llvm-project/clang/test/OpenMP/masked_taskloop_grainsize_messages.cpp

Source group: `group-005878-ab94ddef3b78`
Grouped report: `Docs/researches/groups/group-005878-ab94ddef3b78_research.md`

## `sources/llvm-project/clang/test/OpenMP/masked_taskloop_grainsize_messages.cpp`
Parser/sema test for `grainsize(...)` on `masked taskloop`, including malformed syntax, duplicate clauses, non-value names, zero/negative values, and the mutual-exclusion rule with `num_tasks`. The template and non-template variants ensure both dependent and concrete expression handling. Study note: this file is mainly about clause-shape validation, not runtime scheduling semantics.

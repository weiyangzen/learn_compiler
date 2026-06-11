# Research: sources/llvm-project/clang/test/OpenMP/masked_taskloop_num_tasks_messages.cpp

Source group: `group-005878-ab94ddef3b78`
Grouped report: `Docs/researches/groups/group-005878-ab94ddef3b78_research.md`

## `sources/llvm-project/clang/test/OpenMP/masked_taskloop_num_tasks_messages.cpp`
Diagnostic test for `num_tasks(...)` on `masked taskloop`, mirroring the `grainsize` coverage: parse failures, duplicate clauses, non-values, non-positive arguments, and mutual exclusion with `grainsize`. The template ensures dependent-expression handling and instantiation notes. Integration role is narrow but important because scheduling clauses often share parsing machinery and can regress together.

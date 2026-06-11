# Research: sources/llvm-project/clang/test/OpenMP/masked_taskloop_priority_messages.cpp

Source group: `group-005878-ab94ddef3b78`
Grouped report: `Docs/researches/groups/group-005878-ab94ddef3b78_research.md`

## `sources/llvm-project/clang/test/OpenMP/masked_taskloop_priority_messages.cpp`
Negative test for `priority(...)` on `masked taskloop`. It validates syntax, duplicate-clause rejection, value-name lookup, and the rule that priorities may be zero but not negative. This is straightforward clause sema coverage; study note is the contrast with `num_tasks`/`grainsize`, where positivity is strict, while `priority` allows zero.

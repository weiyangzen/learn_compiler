# Research: sources/llvm-project/clang/test/OpenMP/parallel_masked_taskloop_num_tasks_messages.cpp

Source group: `group-005897-d6dd242b206a`
Grouped report: `Docs/researches/groups/group-005897-d6dd242b206a_research.md`

## `sources/llvm-project/clang/test/OpenMP/parallel_masked_taskloop_num_tasks_messages.cpp`
Purpose: diagnostics for `num_tasks(...)` on `parallel masked taskloop`. It validates parsing, positivity, duplicate-clause rejection, expression type checks, and mutual exclusivity with `grainsize(...)`. Study note: like the grainsize test, this is targeted clause validation with template and non-template coverage.

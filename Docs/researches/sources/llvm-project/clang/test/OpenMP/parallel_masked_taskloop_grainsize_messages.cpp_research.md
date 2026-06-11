# Research: sources/llvm-project/clang/test/OpenMP/parallel_masked_taskloop_grainsize_messages.cpp

Source group: `group-005897-d6dd242b206a`
Grouped report: `Docs/researches/groups/group-005897-d6dd242b206a_research.md`

## `sources/llvm-project/clang/test/OpenMP/parallel_masked_taskloop_grainsize_messages.cpp`
Purpose: diagnostics for `grainsize(...)` on `parallel masked taskloop`. It checks syntax, positivity, duplicate clause rejection, and mutual exclusivity with `num_tasks(...)`. Study note: this is a focused scheduling-clause test; risk is mainly in the clause-conflict diagnostic.

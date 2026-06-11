# Research: sources/llvm-project/clang/test/OpenMP/masked_messages.cpp

Source group: `group-005878-ab94ddef3b78`
Grouped report: `Docs/researches/groups/group-005878-ab94ddef3b78_research.md`

## `sources/llvm-project/clang/test/OpenMP/masked_messages.cpp`
Negative semantic/parsing test suite for pragma-form `omp masked`. It checks duplicate `filter` rejection, invalid clauses like `nowait`/`allocate`, nesting restrictions inside `for`/`sections`/`single`, structured-block requirements, uninitialized-use propagation, and illegal gotos across masked regions. This is parser/sema coverage only; study focus should be which diagnostics are specific to `masked` versus inherited OpenMP structured-block rules.

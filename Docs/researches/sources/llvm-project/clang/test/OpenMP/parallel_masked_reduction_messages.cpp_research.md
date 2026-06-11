# Research: sources/llvm-project/clang/test/OpenMP/parallel_masked_reduction_messages.cpp

Source group: `group-005897-d6dd242b206a`
Grouped report: `Docs/researches/groups/group-005897-d6dd242b206a_research.md`

## `sources/llvm-project/clang/test/OpenMP/parallel_masked_reduction_messages.cpp`
Purpose: exhaustive reduction diagnostics for `parallel masked` across OpenMP 4.5/5.0/5.2/6.0 and multiple C++ language modes. It covers parser recovery, allowed identifiers (`+`, `*`, `min`, `max`, etc.), deprecation of `-` in newer versions, incomplete/const/threadprivate/shared items, overloaded operators, references/aliases not denoting the same object in all threads, and task reductions rejected in older modes. Integration role: major Sema conformance matrix for reduction semantics; risk is very high brittleness because version-specific wording and overload resolution details are encoded directly.

# Research: sources/llvm-project/clang/test/OpenMP/task_priority_messages.cpp

Source group: `group-005980-d945de2391bf`
Grouped report: `Docs/researches/groups/group-005980-d945de2391bf_research.md`

## `sources/llvm-project/clang/test/OpenMP/task_priority_messages.cpp`
- Purpose: negative test for `task priority(...)` parsing and semantic checks.
- Important configuration: plain `-fopenmp` and `-fopenmp-simd`; no version branching.
- Symbols/dependencies: template `tmain`, incomplete `S1`, arithmetic/non-arithmetic expressions, duplicate `priority` clauses, and negative literal validation.
- Integration role: verifies clause parsing and the non-negative-integer requirement for priority expressions.
- Risks/study notes: structurally mirrors `task_final_messages.cpp` / `task_if_messages.cpp`; useful for comparing shared parser helpers across simple expression clauses.

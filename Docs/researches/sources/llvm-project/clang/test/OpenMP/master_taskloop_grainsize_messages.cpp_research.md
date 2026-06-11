# Research: sources/llvm-project/clang/test/OpenMP/master_taskloop_grainsize_messages.cpp

Source group: `group-005879-664a94caebdb`
Grouped report: `Docs/researches/groups/group-005879-664a94caebdb_research.md`

## `sources/llvm-project/clang/test/OpenMP/master_taskloop_grainsize_messages.cpp`
Purpose: parser/Sema diagnostics for `grainsize(...)` on `master taskloop`. It verifies clause syntax, duplicate rejection, positivity, type/value parsing, and mutual exclusion with `num_tasks`.
Important symbols/configuration: templated `tmain`, `main`, `foobool`, `S1`, and OpenMP 5.0/5.1 run variants plus SIMD frontend. Test cases mirror the `num_tasks` suite to ensure consistent taskloop-clause behavior.
Dependencies/integration: targets clause parsing and semantic validation in taskloop-specific OpenMP Sema. Template coverage ensures dependent-expression handling remains stable.
Risks/study notes: mostly grammar and wording sensitive. Helpful as the direct pair to `master_taskloop_num_tasks`-style behavior, though here the mutual-exclusion direction is anchored on `grainsize`.

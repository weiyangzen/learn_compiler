# Research: sources/llvm-project/clang/test/OpenMP/taskloop_simd_grainsize_messages.cpp

Source group: `group-005982-38e3558d9f95`
Grouped report: `Docs/researches/groups/group-005982-38e3558d9f95_research.md`

## `sources/llvm-project/clang/test/OpenMP/taskloop_simd_grainsize_messages.cpp`
- Purpose/config: clause-diagnostic coverage for `grainsize(...)` on `taskloop simd`, under default and OpenMP 5.1 configurations.
- Important symbols/dependencies: template/non-template duplication checks syntax recovery, duplicate clauses, type-name misuse, non-positive integers, and mutual exclusion with `num_tasks`.
- Integration/risk/study notes: mostly the simd-combined analogue of `taskloop_num_tasks_messages.cpp`; study it alongside `num_tasks` to see the identical parsing scaffolding but different semantic constraint and exclusivity rule.

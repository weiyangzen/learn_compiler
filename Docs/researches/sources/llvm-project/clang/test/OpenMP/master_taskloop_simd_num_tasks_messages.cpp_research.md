# Research: sources/llvm-project/clang/test/OpenMP/master_taskloop_simd_num_tasks_messages.cpp

Source group: `group-005881-b38a8dcba1bc`
Grouped report: `Docs/researches/groups/group-005881-b38a8dcba1bc_research.md`

## `sources/llvm-project/clang/test/OpenMP/master_taskloop_simd_num_tasks_messages.cpp`
- Purpose: focused diagnostics for the `num_tasks(...)` clause on `master taskloop simd`.
- Important symbols: template `tmain` and `main` cover missing parentheses, malformed expressions, extra trailing tokens, non-value names, duplicate `num_tasks`, zero/negative constants, and conflict with `grainsize`.
- Dependencies/configuration: uses only `-verify` under both `-fopenmp` and `-fopenmp-simd`; no version split here.
- Integration role: ensures taskloop-specific partitioning clauses are parsed and semantically constrained correctly on the combined `master taskloop simd` form.
- Risks/study notes: narrow in scope but important because `num_tasks` and `grainsize` exclusivity is a taskloop rule, not a generic clause rule.

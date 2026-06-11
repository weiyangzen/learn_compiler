# Research: sources/llvm-project/clang/test/OpenMP/master_taskloop_simd_priority_messages.cpp

Source group: `group-005881-b38a8dcba1bc`
Grouped report: `Docs/researches/groups/group-005881-b38a8dcba1bc_research.md`

## `sources/llvm-project/clang/test/OpenMP/master_taskloop_simd_priority_messages.cpp`
- Purpose: focused diagnostics for the `priority(...)` clause on `master taskloop simd`.
- Important symbols: same structure as the `num_tasks` test, but for `priority`: malformed forms, duplicates, non-value identifiers, extra tokens, and negative-value rejection; `priority(0)` is accepted.
- Dependencies/configuration: `-verify` under both OpenMP modes; no version-specific branches in this file.
- Integration role: checks that task-priority expressions are accepted as integer expressions and that only non-negative constants are rejected at compile time.
- Risks/study notes: intentionally minimal; best read alongside `num_tasks` to distinguish generic clause-expression parsing from clause-specific value-range constraints.

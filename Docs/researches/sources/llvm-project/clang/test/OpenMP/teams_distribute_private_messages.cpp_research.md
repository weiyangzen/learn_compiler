# Research: sources/llvm-project/clang/test/OpenMP/teams_distribute_private_messages.cpp

Source group: `group-006007-1ad4271c0c2a`
Grouped report: `Docs/researches/groups/group-006007-1ad4271c0c2a_research.md`

## `sources/llvm-project/clang/test/OpenMP/teams_distribute_private_messages.cpp`
- Purpose: semantic diagnostic test for `private(...)` on `#pragma omp teams distribute`.
- Important symbols: `omp_default_mem_alloc` drives malformed `allocate(...)` parsing on the same directive; `S1` incomplete type, `S2::S2s` predetermined shared static member, const objects/arrays (`b`, `c`, `ca`, `da`), inaccessible constructors in `S4`/`S5`, `threadprivate` variable `h`, and reference `j`.
- Configuration/dependencies: `-verify` under `-fopenmp` and `-fopenmp-simd`; no IR/runtime checks.
- Integration role: covers clause syntax recovery, invalid list items, const/private restrictions, conflict with predetermined sharing, constructor accessibility for privatization copies, threadprivate rejection, and interaction with sibling clauses (`shared`, `firstprivate`, `reduction`).
- Risks: many diagnostics are order-sensitive on a single pragma line, especially the intentionally malformed `allocate` sequence.
- Study notes: `ba` is allowed because `S2` contains a mutable field, while `ca`/`da` fail; nested `teams distribute private(i)` inside outer `distribute private(i)` shows same-name privatization is acceptable across distinct regions.

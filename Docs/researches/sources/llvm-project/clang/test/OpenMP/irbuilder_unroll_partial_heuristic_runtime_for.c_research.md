# Research: sources/llvm-project/clang/test/OpenMP/irbuilder_unroll_partial_heuristic_runtime_for.c

Source group: `group-005877-778558911cdd`
Grouped report: `Docs/researches/groups/group-005877-778558911cdd_research.md`

## `sources/llvm-project/clang/test/OpenMP/irbuilder_unroll_partial_heuristic_runtime_for.c`
- Purpose: same heuristic partial-unroll scenario as the constant case, but with runtime trip count `n`.
- Important symbols/config: `unroll_partial_heuristic_runtime_for`; capture helper reads `n` from context; checked IR still tiles by factor `4` before static scheduling.
- Integration/risk/study notes: confirms heuristic choice is independent of compile-time-known trip count in this setup; useful contrast with the TODO in the constant-trip test.

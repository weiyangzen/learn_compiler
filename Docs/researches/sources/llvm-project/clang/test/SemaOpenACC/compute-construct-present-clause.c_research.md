# Research: sources/llvm-project/clang/test/SemaOpenACC/compute-construct-present-clause.c

Source group: `group-006088-5d6ec0445e2a`
Grouped report: `Docs/researches/groups/group-006088-5d6ec0445e2a_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/compute-construct-present-clause.c`
Purpose: semantic validation for compute `present` in C. `uses` covers accepted scalars/pointers/arrays/composite members and rejects arbitrary expressions, pointer sections without inferable length, out-of-range array sections, casts, and `loop` usage. Integration role: defines presence-only varlist legality for compute constructs. Risk: nearly all behavior is shared infrastructure, so this file mainly catches clause-table wiring mistakes.

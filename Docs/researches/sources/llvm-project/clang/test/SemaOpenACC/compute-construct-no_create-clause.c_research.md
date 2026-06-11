# Research: sources/llvm-project/clang/test/SemaOpenACC/compute-construct-no_create-clause.c

Source group: `group-006088-5d6ec0445e2a`
Grouped report: `Docs/researches/groups/group-006088-5d6ec0445e2a_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/compute-construct-no_create-clause.c`
Purpose: semantic checks for compute `no_create` in C. `uses` exercises accepted varlists and sub-arrays plus invalid arbitrary expressions, pointer-without-length sections, out-of-bounds array sections, and `loop` rejection. Integration role: anchors this presence-only clause against the shared varlist checker. Risk: simple but overlaps heavily with `present/create/copy*`, so duplicated behavior can drift.

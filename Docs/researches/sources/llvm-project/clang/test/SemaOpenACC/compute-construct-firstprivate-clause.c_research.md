# Research: sources/llvm-project/clang/test/SemaOpenACC/compute-construct-firstprivate-clause.c

Source group: `group-006088-5d6ec0445e2a`
Grouped report: `Docs/researches/groups/group-006088-5d6ec0445e2a_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/compute-construct-firstprivate-clause.c`
Purpose: semantic checks for compute `firstprivate` in C. `uses` verifies legality on `parallel`/`serial` but not `kernels`, plus accepted arrays/composite members and rejected arbitrary expressions or invalid array sections. Integration role: isolates `firstprivate` from generic private-like handling by asserting directive applicability. Risk: shares most varlist machinery with other clauses, so regressions may surface across many files at once.

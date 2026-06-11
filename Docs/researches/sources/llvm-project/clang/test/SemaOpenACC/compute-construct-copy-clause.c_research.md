# Research: sources/llvm-project/clang/test/SemaOpenACC/compute-construct-copy-clause.c

Source group: `group-006088-5d6ec0445e2a`
Grouped report: `Docs/researches/groups/group-006088-5d6ec0445e2a_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/compute-construct-copy-clause.c`
Purpose: semantic validation for compute-construct `copy` clauses in C under `-verify`. Important coverage includes deprecated aliases `pcopy`/`present_or_copy`, valid varlist forms, sub-array bounds diagnostics, loop-directive rejection, pointer-array corner cases, and modifier validation in `ModList`; dependencies are Clang’s expected-warning/expected-error harness. Integration role: locks down C parsing/semantic rules for `copy` on `parallel`/`serial`/`kernels`. Risk: diagnostics are string-sensitive, and the pointer-vs-array inference rules here are easy to regress.

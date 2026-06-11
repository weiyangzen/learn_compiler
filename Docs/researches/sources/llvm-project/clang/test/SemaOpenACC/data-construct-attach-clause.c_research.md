# Research: sources/llvm-project/clang/test/SemaOpenACC/data-construct-attach-clause.c

Source group: `group-006088-5d6ec0445e2a`
Grouped report: `Docs/researches/groups/group-006088-5d6ec0445e2a_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/data-construct-attach-clause.c`
Purpose: semantic validation for `attach` on data constructs in C. `uses` checks pointer-only acceptance across scalars, arrays, pointer arrays, struct objects, and members, while also asserting directive applicability (`data` and `enter data` yes, `exit data`/`host_data` no). Integration role: this is the data-construct analogue of compute `deviceptr`/`attach` pointer checks. Risk: easy place for mistaken acceptance of array or conversion expressions.

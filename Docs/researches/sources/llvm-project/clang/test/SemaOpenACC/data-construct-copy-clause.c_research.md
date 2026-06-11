# Research: sources/llvm-project/clang/test/SemaOpenACC/data-construct-copy-clause.c

Source group: `group-006088-5d6ec0445e2a`
Grouped report: `Docs/researches/groups/group-006088-5d6ec0445e2a_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/data-construct-copy-clause.c`
Purpose: semantic validation for `copy` on `data` constructs in C. `uses` covers alias warnings, legal varlists, invalid expressions/sub-arrays/casts, and rejection on `enter data`/`exit data`/`host_data`; `ModList` checks allowed modifiers (`always`, `alwaysin`, `alwaysout`, `capture`) and rejects `readonly`/`zero`. Integration role: defines the data-construct `copy` contract separately from compute constructs. Risk/study: good comparison point with `compute-construct-copy-clause.c` to see where the same clause changes applicability but not core varlist rules.

# Research: sources/llvm-project/clang/test/SemaOpenACC/compute-construct-create-clause.c

Source group: `group-006088-5d6ec0445e2a`
Grouped report: `Docs/researches/groups/group-006088-5d6ec0445e2a_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/compute-construct-create-clause.c`
Purpose: semantic coverage for compute `create` in C, with alias warnings for `pcreate` and `present_or_create`. `uses` and `ModList` check legal arrays/composites, invalid expressions and casts, invalid custom modifiers, and clause/directive legality; only `zero` and `capture` survive the modifier filter. Integration role: anchors `create`’s unique modifier restrictions against the shared varlist parser. Risk: this clause has many “not valid on create” diagnostics, so message churn can be high.

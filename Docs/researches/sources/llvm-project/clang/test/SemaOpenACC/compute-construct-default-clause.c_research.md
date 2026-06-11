# Research: sources/llvm-project/clang/test/SemaOpenACC/compute-construct-default-clause.c

Source group: `group-006088-5d6ec0445e2a`
Grouped report: `Docs/researches/groups/group-006088-5d6ec0445e2a_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/compute-construct-default-clause.c`
Purpose: validates `default` clause multiplicity and directive applicability in C. `SingleOnly` checks `default(none)` and `default(present)`, duplicate-clause notes, malformed syntax (`expected '('`), and rejection on `loop` and `wait`; the run mode is `-verify`. Integration role: pins clause cardinality rules on compute/data constructs. Risk: mostly parser/diagnostic coverage, so changes to clause ordering or message wording can break it.

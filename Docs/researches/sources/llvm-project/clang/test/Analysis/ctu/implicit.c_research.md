# Research: sources/llvm-project/clang/test/Analysis/ctu/implicit.c

Source group: `group-005038-4366cf538ddb`
Grouped report: `Docs/researches/groups/group-005038-4366cf538ddb_research.md`

## `sources/llvm-project/clang/test/Analysis/ctu/implicit.c`
CTU regression for importing `testStaticImplicit` from `Inputs/import.c`. The main check is that in CTU mode `testStaticImplicit()` resolves to `4`, while single-TU mode stays `UNKNOWN`; `display-ctu-progress` also asserts that import activity occurred.

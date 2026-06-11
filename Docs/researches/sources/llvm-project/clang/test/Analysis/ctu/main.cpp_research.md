# Research: sources/llvm-project/clang/test/Analysis/ctu/main.cpp

Source group: `group-005038-4366cf538ddb`
Grouped report: `Docs/researches/groups/group-005038-4366cf538ddb_research.md`

## `sources/llvm-project/clang/test/Analysis/ctu/main.cpp`
Primary C++ CTU feature matrix. It drives imported free functions, namespace members, class/static/virtual members, chained imports, anonymous structs, macro diagnostics, imported constants/aggregates/unions, incomplete default parameters, and delegate constructors; separate verify prefixes distinguish new two-phase CTU from old one-go behavior. Study note: many expectations are paired `TRUE`/`UNKNOWN` to document exactly where CTU adds precision over single-TU analysis.

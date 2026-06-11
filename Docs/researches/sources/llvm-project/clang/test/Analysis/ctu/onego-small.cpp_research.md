# Research: sources/llvm-project/clang/test/Analysis/ctu/onego-small.cpp

Source group: `group-005038-4366cf538ddb`
Grouped report: `Docs/researches/groups/group-005038-4366cf538ddb_research.md`

## `sources/llvm-project/clang/test/Analysis/ctu/onego-small.cpp`
Checks that a small imported function can inline during CTU phase 1 even when CTU worklist execution is effectively disabled by node limits. `ctu-phase1-inlining=none` should leave `bar()` as `UNKNOWN`, while `small` should prove `y == 0`; the progress check also ensures the AST was loaded.

# Research: sources/llvm-project/clang/test/Analysis/ctu/diag/invlist-missing.cpp

Source group: `group-005038-4366cf538ddb`
Grouped report: `Docs/researches/groups/group-005038-4366cf538ddb_research.md`

## `sources/llvm-project/clang/test/Analysis/ctu/diag/invlist-missing.cpp`
Missing-file test for `ctu-invocation-list`. A call to `foo(1)` forces `loadFromSource()` and should yield an “error opening … required by the CrossTU functionality” message.

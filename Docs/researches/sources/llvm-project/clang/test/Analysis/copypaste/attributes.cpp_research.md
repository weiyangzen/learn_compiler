# Research: sources/llvm-project/clang/test/Analysis/copypaste/attributes.cpp

Source group: `group-005038-4366cf538ddb`
Grouped report: `Docs/researches/groups/group-005038-4366cf538ddb_research.md`

## `sources/llvm-project/clang/test/Analysis/copypaste/attributes.cpp`
Checks that statement attributes affect clone signatures. `foo1` and `foo2` differ only by `[[clang::fallthrough]]`, and the file asserts this must be enough to avoid a clone report.

# Research: sources/llvm-project/clang/test/SemaCXX/2008-01-11-BadWarning.cpp

Source group: `group-006061-fedbe540761f`
Grouped report: `Docs/researches/groups/group-006061-fedbe540761f_research.md`

## `sources/llvm-project/clang/test/SemaCXX/2008-01-11-BadWarning.cpp`
One-line regression ensuring pointer arithmetic on `void**` under `-Wall` does not spuriously warn. `f` is the sole symbol; this is diagnostic stability coverage.

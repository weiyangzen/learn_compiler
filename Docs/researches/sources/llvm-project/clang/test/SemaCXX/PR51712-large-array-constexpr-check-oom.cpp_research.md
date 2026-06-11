# Research: sources/llvm-project/clang/test/SemaCXX/PR51712-large-array-constexpr-check-oom.cpp

Source group: `group-006061-fedbe540761f`
Grouped report: `Docs/researches/groups/group-006061-fedbe540761f_research.md`

## `sources/llvm-project/clang/test/SemaCXX/PR51712-large-array-constexpr-check-oom.cpp`
Resource-usage regression: a gigantic global array should not cause Clang to OOM during constexpr-related analysis under constrained `ulimit`. There is no semantic interest beyond memory behavior.

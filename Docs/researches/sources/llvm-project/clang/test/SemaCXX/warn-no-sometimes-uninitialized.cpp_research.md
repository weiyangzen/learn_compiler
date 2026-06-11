# Research: sources/llvm-project/clang/test/SemaCXX/warn-no-sometimes-uninitialized.cpp

Source group: `group-006082-5406baa9b008`
Grouped report: `Docs/researches/groups/group-006082-5406baa9b008_research.md`

## `sources/llvm-project/clang/test/SemaCXX/warn-no-sometimes-uninitialized.cpp`
Purpose: confirms `-Wno-sometimes-uninitialized` suppresses path-sensitive “sometimes” warnings but not hard uninitialized use passed by const reference. The single function `f` is effectively a warning-group boundary test.

# Research: sources/llvm-project/clang/test/SemaCXX/PR5086-ambig-resolution-enum.cpp

Source group: `group-006061-fedbe540761f`
Grouped report: `Docs/researches/groups/group-006061-fedbe540761f_research.md`

## `sources/llvm-project/clang/test/SemaCXX/PR5086-ambig-resolution-enum.cpp`
No-diagnostics overload resolution case where an `enum` argument should disambiguate between `fun1(int, E)` and `fun1(unsigned, const char*)`. It guards ranking with enum exact matches.

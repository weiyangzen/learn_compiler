# Research: sources/llvm-project/clang/test/SemaCXX/warn-c++11-extensions.cpp

Source group: `group-006081-00ee8ed6f967`
Grouped report: `Docs/researches/groups/group-006081-00ee8ed6f967_research.md`

## `sources/llvm-project/clang/test/SemaCXX/warn-c++11-extensions.cpp`
Purpose: verifies `-Wc++11-extensions` in C++98 mode for `long long`, scoped enums, and attributes. Important symbols are `ll1`, `ull1`, `E1`, `E2`, and `func`. Integration role is extension-warning gating by standard mode. Study note: even literal suffixes are individually diagnosed.

# Research: sources/llvm-project/clang/test/CXX/temp/temp.param/p8-cxx20.cpp

Source group: `group-005099-ac3769052d48`
Grouped report: `Docs/researches/groups/group-005099-ac3769052d48_research.md`

## `sources/llvm-project/clang/test/CXX/temp/temp.param/p8-cxx20.cpp`
Purpose: C++20 template parameter objects and constant destruction. `B` / `C` show NTTP object constness and address identity, `check` verifies same-type same-value objects coalesce, and `ConstDestruction` checks that NTTP objects must be constant-destroyable, including in SFINAE contexts; the main risk area is constant-expression evaluation of destructors.

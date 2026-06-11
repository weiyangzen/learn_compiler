# Research: sources/llvm-project/clang/test/SemaCXX/constexpr-array-init.cpp

Source group: `group-006066-43c005c6636d`
Grouped report: `Docs/researches/groups/group-006066-43c005c6636d_research.md`

## `sources/llvm-project/clang/test/SemaCXX/constexpr-array-init.cpp`
Purpose: crash regression for multidimensional constexpr array initialization with filler expressions. `Foo` uses a constexpr constructor calling `get_int()`, and `bar[2][1]` plus `static_assert`s verify both rows are initialized. Integration role is array-filler constant-evaluation stability; risk is reuse/mis-evaluation of filler expressions across elements.

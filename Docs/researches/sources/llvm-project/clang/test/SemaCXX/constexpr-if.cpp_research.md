# Research: sources/llvm-project/clang/test/SemaCXX/constexpr-if.cpp

Source group: `group-006066-43c005c6636d`
Grouped report: `Docs/researches/groups/group-006066-43c005c6636d_research.md`

## `sources/llvm-project/clang/test/SemaCXX/constexpr-if.cpp`
Purpose: tiny regression for comparing the address of a `consteval` function inside `if constexpr`. `fn1` is immediate, `fn2` performs `if constexpr (&fn1 != nullptr)`. Integration role is a narrow acceptance test that such expressions are allowed in this context.

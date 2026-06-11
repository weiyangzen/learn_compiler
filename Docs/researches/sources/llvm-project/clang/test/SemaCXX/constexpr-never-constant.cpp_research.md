# Research: sources/llvm-project/clang/test/SemaCXX/constexpr-never-constant.cpp

Source group: `group-006066-43c005c6636d`
Grouped report: `Docs/researches/groups/group-006066-43c005c6636d_research.md`

## `sources/llvm-project/clang/test/SemaCXX/constexpr-never-constant.cpp`
Purpose: tests `-Winvalid-constexpr` for functions that can never produce a constant expression, using `throw` as the disqualifying construct. It also checks pragma suppression and GH149041 cases that should not warn (`extern const bool&` and reference parameters). Integration role is warning-policy coverage; risk is interaction between `-Wno-invalid-constexpr`, `-Werror`, and standard mode defaults.

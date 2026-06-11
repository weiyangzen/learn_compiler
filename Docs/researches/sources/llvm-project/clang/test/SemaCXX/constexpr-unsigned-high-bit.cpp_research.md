# Research: sources/llvm-project/clang/test/SemaCXX/constexpr-unsigned-high-bit.cpp

Source group: `group-006066-43c005c6636d`
Grouped report: `Docs/researches/groups/group-006066-43c005c6636d_research.md`

## `sources/llvm-project/clang/test/SemaCXX/constexpr-unsigned-high-bit.cpp`
Purpose: regression for unsigned increment/decrement across signed boundary constants. `inc()` starts from `INT_MAX`, `dec()` from `INT_MIN`, and both should evaluate without bogus range warnings. Integration role is diagnostic hygiene for unsigned arithmetic in constexpr.

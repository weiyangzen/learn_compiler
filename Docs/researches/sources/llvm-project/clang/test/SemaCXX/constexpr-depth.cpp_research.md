# Research: sources/llvm-project/clang/test/SemaCXX/constexpr-depth.cpp

Source group: `group-006066-43c005c6636d`
Grouped report: `Docs/researches/groups/group-006066-43c005c6636d_research.md`

## `sources/llvm-project/clang/test/SemaCXX/constexpr-depth.cpp`
Purpose: checks `-fconstexpr-depth` enforcement with macro-controlled recursion depth. `depth(int)` is intentionally recursive, `kBad` must fail at `MAX + 1`, and `kGood` must pass at `MAX`. Integration role is recursion-limit policy; risk is note formatting or off-by-one depth accounting.

# Research: sources/llvm-project/clang/test/OpenMP/split_member_ctor.cpp

Source group: `group-005916-364459b1abe1`
Grouped report: `Docs/researches/groups/group-005916-364459b1abe1_research.md`

## `sources/llvm-project/clang/test/OpenMP/split_member_ctor.cpp`
Checks `split` inside a constructor whose trip count depends on a data member. `S::S()` initializes `n(10)` then runs a split loop over `i < n`, and the check looks for `.split.iv` in the constructor body. Dependencies are C++ ctor codegen, member initialization ordering, and split transformation. Risk is mishandling member-based bounds or constructor-context statement transformation.

# Research: sources/llvm-project/clang/test/SemaCXX/cxx2a-virtual-base-used.cpp

Source group: `group-006069-2f5f4099b636`
Grouped report: `Docs/researches/groups/group-006069-2f5f4099b636_research.md`

## `sources/llvm-project/clang/test/SemaCXX/cxx2a-virtual-base-used.cpp`
Purpose: positive regression for a prior assertion involving qualified member access through a virtual base. Important symbols are `A`, `B : virtual A`, `X : B`, and `x.B::y = 1`. Integration role is robustness of member access / base path handling.

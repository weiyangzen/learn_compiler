# Research: sources/llvm-project/clang/test/Layout/ms-x86-alias-avoidance-padding.cpp

Source group: `group-005834-5153642fa30e`
Grouped report: `Docs/researches/groups/group-005834-5153642fa30e_research.md`

## `sources/llvm-project/clang/test/Layout/ms-x86-alias-avoidance-padding.cpp`
Purpose: regression suite for MS x86/x64 empty-base and virtual-base placement, especially padding inserted to avoid aliasing distinct subobjects. Important symbols include families `AT*`, `BT*`, `T*`, `RZ*`, `JD`, and many empty/non-empty bases arranged to stress overlapping-address constraints, vbtable/vftable placement, and target-pointer-size differences. Integration role: this exercises layout heuristics that choose padding/offsets for distinct base identities; risk is high because tiny offset changes can silently break ABI, and comments note known MSVC divergences in several cases.

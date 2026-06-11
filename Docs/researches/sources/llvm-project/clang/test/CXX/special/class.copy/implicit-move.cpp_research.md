# Research: sources/llvm-project/clang/test/CXX/special/class.copy/implicit-move.cpp

Source group: `group-005097-a82a4b4e9050`
Grouped report: `Docs/researches/groups/group-005097-a82a4b4e9050_research.md`

## `sources/llvm-project/clang/test/CXX/special/class.copy/implicit-move.cpp`
Purpose: large semantic matrix for when move constructors/assignments are declared, deleted, suppressed, or fallback to copy, including noexcept effects, inaccessible members, virtual bases, and DR1402 behavior. `ThrowingCopy`, `Has*` types, `NoMove*`, and `VbaseMove` drive the cases. Integration/risk: this is core special-member semantics coverage with several subtle warning paths.

# Research: sources/llvm-project/clang/test/Modules/submodule-visibility-cycles.cpp

Source group: `group-005840-918161e66a14`
Grouped report: `Docs/researches/groups/group-005840-918161e66a14_research.md`

## `sources/llvm-project/clang/test/Modules/submodule-visibility-cycles.cpp`
Purpose: verifies local-submodule-visibility handles cyclic submodule references without making everything visible. Important symbols are `C1` and `C2`; `C2` is intentionally unavailable until `cycle2.h` is included. Integration role is enforcing visibility in cyclic graphs.

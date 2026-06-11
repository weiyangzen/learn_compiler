# Research: sources/llvm-project/clang/test/Modules/search-partitions.cpp

Source group: `group-005840-918161e66a14`
Grouped report: `Docs/researches/groups/group-005840-918161e66a14_research.md`

## `sources/llvm-project/clang/test/Modules/search-partitions.cpp`
Purpose: tests finding module partitions by name from a prebuilt-module path. Important symbols are module `A` with partitions `Part1`, `Part2`, `Part3`, imported in `moduleA.cpp` via `import :Part1; export import :Part2; import :Part3;`. Integration role is partition discovery for both full and reduced BMI builds.

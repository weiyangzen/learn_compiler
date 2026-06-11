# Research: sources/llvm-project/clang/test/SemaCXX/warn-unsafe-buffer-usage-fixits-array-inits-ptr.cpp

Source group: `group-006084-f5455fd44930`
Grouped report: `Docs/researches/groups/group-006084-f5455fd44930_research.md`

## `sources/llvm-project/clang/test/SemaCXX/warn-unsafe-buffer-usage-fixits-array-inits-ptr.cpp`
Purpose: same assignment-propagation idea, but for pointer initialization from arrays. The main distinction is whether later use makes the pointer unsafe and whether the fixer can safely rewrite the pointer declaration to `std::span` without hardcoding array extent in fragile ways. Integration role is constructor/initializer handling for declaration-site conversions. Study note: the large extent constant demonstrates the fixer should preserve source spelling rather than normalize values.

# Research: sources/llvm-project/clang/test/CodeGenCXX/ms-vdtors-devirtualization.cpp

Source group: `group-005791-4fdc352ebf46`
Grouped report: `Docs/researches/groups/group-005791-4fdc352ebf46_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/ms-vdtors-devirtualization.cpp`
Purpose: checks when delete[] on final/known dynamic types can devirtualize to direct destructor loops instead of calling vector deleting destructors through the vtable. Important symbols are `A final`, `B` with final dtor, abstract `D`, and `case1`–`case4`. Dependencies/integration: MSVC delete[] lowering on x86/x64. Risks/study notes: contrast is the point: concrete final cases inline array destruction; abstract/polymorphic `D` still calls through the vtable.

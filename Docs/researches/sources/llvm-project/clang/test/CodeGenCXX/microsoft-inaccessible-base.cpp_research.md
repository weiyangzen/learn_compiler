# Research: sources/llvm-project/clang/test/CodeGenCXX/microsoft-inaccessible-base.cpp

Source group: `group-005791-4fdc352ebf46`
Grouped report: `Docs/researches/groups/group-005791-4fdc352ebf46_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/microsoft-inaccessible-base.cpp`
Purpose: verifies pointer conversion chooses the direct `A` base path in multiple-inheritance layouts under MS compatibility. Key cases are `C : A, B` and `D : B, A`, where `a_from_c` should be identity and `a_from_d` should add 8 bytes on x64. Dependencies/integration: depends on Windows/MSVC object layout and implicit base-cast codegen. Risks/study notes: useful for studying base-path selection independent of access control; offset expectations are layout-sensitive.

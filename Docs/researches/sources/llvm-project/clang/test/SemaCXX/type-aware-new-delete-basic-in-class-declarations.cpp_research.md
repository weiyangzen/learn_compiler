# Research: sources/llvm-project/clang/test/SemaCXX/type-aware-new-delete-basic-in-class-declarations.cpp

Source group: `group-006077-94f2e26d315d`
Grouped report: `Docs/researches/groups/group-006077-94f2e26d315d_research.md`

## `sources/llvm-project/clang/test/SemaCXX/type-aware-new-delete-basic-in-class-declarations.cpp`
Purpose: in-class declaration counterpart to the previous file. Important symbols: `S`..`S13`, template/member typed allocators, destroying delete conflicts, alias-based forms, and extension warnings under `clangext` verify mode. Dependencies/integration: verifies class-scope syntax validity, extension warnings, dependent-parameter restrictions, and incompatibility between type-aware and destroying delete. Risks/study notes: good study file for what declarations are merely an extension warning versus hard semantic errors.

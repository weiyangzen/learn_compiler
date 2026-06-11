# Research: sources/llvm-project/clang/test/Sema/attr-nonblocking-constraints-ms.cpp

Source group: `group-006049-6f7c267cfa1e`
Grouped report: `Docs/researches/groups/group-006049-6f7c267cfa1e_research.md`

## `sources/llvm-project/clang/test/Sema/attr-nonblocking-constraints-ms.cpp`
Purpose: MS-extension-specific constraint test for `[[clang::nonblocking]]`, especially `__try/__except` and `__declspec(property(...))` accessors. Important symbols are `f1`, `S::x`, `S::nb`, and `S::nb2`; integration role is function-effects analysis reaching through MS-specific syntax, with risk around property getter inference.

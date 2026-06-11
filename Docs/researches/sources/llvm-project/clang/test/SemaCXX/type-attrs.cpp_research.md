# Research: sources/llvm-project/clang/test/SemaCXX/type-attrs.cpp

Source group: `group-006077-94f2e26d315d`
Grouped report: `Docs/researches/groups/group-006077-94f2e26d315d_research.md`

## `sources/llvm-project/clang/test/SemaCXX/type-attrs.cpp`
Purpose: warns about putting calling-convention attributes on function types in a GCC-incompatible way. Important symbols: `f/g/i` with `[[gnu::cdecl]]`, `[[gnu::stdcall]]`, `[[gnu::fastcall]]`. Dependencies/integration: Win32 triple, `-Wgcc-compat`, and C++11 attributes. Risks/study notes: diagnostic policy test rather than semantic rejection.

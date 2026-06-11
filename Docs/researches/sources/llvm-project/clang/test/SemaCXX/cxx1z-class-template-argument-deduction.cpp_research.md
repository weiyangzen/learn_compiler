# Research: sources/llvm-project/clang/test/SemaCXX/cxx1z-class-template-argument-deduction.cpp

Source group: `group-006069-2f5f4099b636`
Grouped report: `Docs/researches/groups/group-006069-2f5f4099b636_research.md`

## `sources/llvm-project/clang/test/SemaCXX/cxx1z-class-template-argument-deduction.cpp`
Purpose: broad C++17 CTAD semantic regression test, split by `#if ERRORS` so one mode exercises diagnostics and the other ensures no stray undefined-internal warnings. Important symbols are local stand-ins like `std::initializer_list`, `vector`, `tuple`, many explicit/implicit deduction guides, and issue-specific namespaces (`ambiguity`, `nondeducible`, `member_guides`, GH/PR namespaces). Integration role is front-end Sema coverage for deduction-guide selection, access control, dependent contexts, alias-template CTAD warnings, overload ambiguity, and crash regressions; risk areas are explicit-vs-copy-list init, dependent guide instantiation, access mismatches, and FIXMEs that mark behavior still under design.

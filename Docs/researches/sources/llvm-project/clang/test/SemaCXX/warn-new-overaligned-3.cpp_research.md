# Research: sources/llvm-project/clang/test/SemaCXX/warn-new-overaligned-3.cpp

Source group: `group-006082-5406baa9b008`
Grouped report: `Docs/researches/groups/group-006082-5406baa9b008_research.md`

## `sources/llvm-project/clang/test/SemaCXX/warn-new-overaligned-3.cpp`
Purpose: regression test that including `<new>`-like declarations from a system header does not suppress legitimate overaligned-allocation warnings before C++17. Important split is `precxx17` vs C++17+, plus placement new in `test2` that should not warn; integration is language-version-sensitive default allocator guarantees.

# Research: sources/llvm-project/clang/test/Modules/merge-anon-in-template-2.cpp

Source group: `group-005839-030cd614afc5`
Grouped report: `Docs/researches/groups/group-005839-030cd614afc5_research.md`

## `sources/llvm-project/clang/test/Modules/merge-anon-in-template-2.cpp`
Purpose/role: checks merging of anonymous union members inside templates across two header units that each define `S<T>`. Important symbols/configuration: header units `hu-01.h` and `hu-02.h`, both define `template <typename T> struct S { union { T x; }; };`, second unit defines `inline void f(S<int> s = {}) { s.x; }`. Dependencies/integration: `main.cpp` imports both header units and uses `S<int>` before and after importing the second. Risks/study notes: tests anonymous-member equivalence without direct module import between the units.

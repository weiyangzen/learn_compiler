# Research: sources/llvm-project/clang/test/SemaCXX/new-delete-cxx0x.cpp

Source group: `group-006074-511779539651`
Grouped report: `Docs/researches/groups/group-006074-511779539651_research.md`

## `sources/llvm-project/clang/test/SemaCXX/new-delete-cxx0x.cpp`
- `Purpose / integration`: C++11 array-new semantic test for negative/oversized bounds, initializer coverage, default-constructor requirements, and aggregate/brace-elision interactions.
- `Key points`: `T` lacks default ctor, so `new T[3]{1,2}` and runtime-sized `new T[n]{...}` diagnose trailing-element initialization; `U` adds aggregate nesting to make the cases more complex. Study note: this file is useful for when array-new checks “missing elements” default construction.

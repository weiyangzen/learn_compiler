# Research: sources/llvm-project/clang/test/Analysis/dtor-cxx11.cpp

Source group: `group-005039-206141115555`
Grouped report: `Docs/researches/groups/group-005039-206141115555_research.md`

## `sources/llvm-project/clang/test/Analysis/dtor-cxx11.cpp`
No-diagnostic regression for range-for over an initializer-list of temporaries with user destructors. It ensures destructor modeling in C++11 brace-init loops does not destabilize analysis.

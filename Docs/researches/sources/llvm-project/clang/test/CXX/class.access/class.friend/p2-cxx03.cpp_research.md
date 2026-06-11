# Research: sources/llvm-project/clang/test/CXX/class.access/class.friend/p2-cxx03.cpp

Source group: `group-005090-0fe4c5b0193b`
Grouped report: `Docs/researches/groups/group-005090-0fe4c5b0193b_research.md`

## `sources/llvm-project/clang/test/CXX/class.access/class.friend/p2-cxx03.cpp`
- Purpose: standard-version regression for befriending a dependent type `friend T;`.
- Key symbols: template `X0<T>` instantiated with class, pointer, `int`, and enum.
- Dependencies / role / risks: C++03 warns as extension; C++11+ accepts. Small file but important for language-version gating.

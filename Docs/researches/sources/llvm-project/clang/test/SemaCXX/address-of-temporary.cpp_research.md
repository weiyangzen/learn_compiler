# Research: sources/llvm-project/clang/test/SemaCXX/address-of-temporary.cpp

Source group: `group-006061-fedbe540761f`
Grouped report: `Docs/researches/groups/group-006061-fedbe540761f_research.md`

## `sources/llvm-project/clang/test/SemaCXX/address-of-temporary.cpp`
Warns on taking the address of temporary objects directly and through array-to-pointer decay. The `PointerToArrayDecay` namespace is the key study area: Clang tracks when a pointer into a temporary array/object will dangle at the end of the full-expression.

# Research: sources/llvm-project/clang/test/SemaCXX/virtual-function-in-union.cpp

Source group: `group-006081-00ee8ed6f967`
Grouped report: `Docs/researches/groups/group-006081-00ee8ed6f967_research.md`

## `sources/llvm-project/clang/test/SemaCXX/virtual-function-in-union.cpp`
Purpose: single-rule test that unions cannot declare virtual functions. Symbols are just `union U` and `foo`; integration role is baseline class/union semantic enforcement. Study note: this ensures Clang rejects virtual dispatch metadata on union types early.

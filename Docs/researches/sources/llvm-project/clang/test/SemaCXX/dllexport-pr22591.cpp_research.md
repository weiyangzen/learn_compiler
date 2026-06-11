# Research: sources/llvm-project/clang/test/SemaCXX/dllexport-pr22591.cpp

Source group: `group-006071-97f307cbe60b`
Grouped report: `Docs/researches/groups/group-006071-97f307cbe60b_research.md`

## `sources/llvm-project/clang/test/SemaCXX/dllexport-pr22591.cpp`
Purpose: regression for dllexported classes forcing implicit special-member generation in old MSVC-style modes, especially with inaccessible constructors. Symbols are `NonCopyable` and dllexported `S`. Integration role: ensures pre-C++11 MS ABI export paths still instantiate enough to diagnose inaccessible members, while newer modes avoid spurious errors.

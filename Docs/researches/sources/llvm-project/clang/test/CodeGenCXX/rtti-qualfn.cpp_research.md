# Research: sources/llvm-project/clang/test/CodeGenCXX/rtti-qualfn.cpp

Source group: `group-005794-ac6c95118eb8`
Grouped report: `Docs/researches/groups/group-005794-ac6c95118eb8_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/rtti-qualfn.cpp`
C++17 RTTI test for `noexcept`-qualified function pointer and member-pointer types, then throwing those values to ensure the correct typeinfo descriptors are used by exception lowering. Key symbols are `_ZTIPDoFvvE` and `_ZTIM1ADoFvvE`; study focus is how `noexcept` becomes a pointer-type-info flag.

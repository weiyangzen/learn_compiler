# Research: sources/llvm-project/clang/test/CodeGenCXX/cxx11-initializer-array-new.cpp

Source group: `group-005783-a6722e084f10`
Grouped report: `Docs/researches/groups/group-005783-a6722e084f10_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/cxx11-initializer-array-new.cpp`
Tests `new` of multidimensional arrays with brace initialization, including array cookies for nontrivial element types, explicit initializer prefixes, default-construction of the remainder, and memset-zeroing for trivial types. Key globals are `p`, `q`, `r`, runtime `n`, and types `S` and `T`; the main risk is wrong cookie math or incorrect partial-tail initialization.

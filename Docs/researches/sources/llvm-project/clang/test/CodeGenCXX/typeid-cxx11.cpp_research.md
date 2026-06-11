# Research: sources/llvm-project/clang/test/CodeGenCXX/typeid-cxx11.cpp

Source group: `group-005796-cf5e6752faae`
Grouped report: `Docs/researches/groups/group-005796-cf5e6752faae_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/typeid-cxx11.cpp`
This is the non-address-space baseline for the previous test: `items`, `x`, and `y` must constant-fold to direct RTTI pointers in ordinary pointer space. It exercises `typeid(T)` inside `constexpr` aggregate construction and `typeid(B{})` on a prvalue. Study note: use it as the simplest reference before reading the address-space variant.

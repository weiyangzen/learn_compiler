# Research: sources/llvm-project/clang/test/CodeGenCXX/vtable-constexpr.cpp

Source group: `group-005797-331e8e652085`
Grouped report: `Docs/researches/groups/group-005797-331e8e652085_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/vtable-constexpr.cpp`
Purpose: host-target equivalent of the previous test, checking ordinary Itanium vtable contents for `constexpr` virtuals. Important symbols are `B`, `CBase`, `C`, and checks for `_ZTV1B`, `_ZTV1C`, and emitted `C::f`. Dependencies are C++20 and Itanium ABI vtable/key-function logic. Study note: compare mentally with the `consteval` tests; `constexpr` stays in the vtable, `consteval` does not.

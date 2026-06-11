# Research: sources/llvm-project/clang/test/CodeGenCXX/vtable-constexpr-address-space.cpp

Source group: `group-005797-331e8e652085`
Grouped report: `Docs/researches/groups/group-005797-331e8e652085_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/vtable-constexpr-address-space.cpp`
Purpose: verify that `constexpr` virtuals still appear in vtables on AMDGPU because they remain runtime-callable, while also confirming they are implicitly inline and therefore not key functions. Important symbols are `B`, `CBase`, and `C`, with checks for `addrspace(1)` `_ZTV*` and emitted `C::f`. Dependencies are C++20 constexpr semantics plus Itanium/address-space vtable lowering. Risk/study note: the key-function rule is the interesting part here, not just slot presence.

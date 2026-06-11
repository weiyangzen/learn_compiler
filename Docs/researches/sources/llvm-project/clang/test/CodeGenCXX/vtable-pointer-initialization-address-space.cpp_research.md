# Research: sources/llvm-project/clang/test/CodeGenCXX/vtable-pointer-initialization-address-space.cpp

Source group: `group-005797-331e8e652085`
Grouped report: `Docs/researches/groups/group-005797-331e8e652085_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/vtable-pointer-initialization-address-space.cpp`
Purpose: verify constructor/destructor vfptr stores for base-plus-field objects on AMDGPU/spirv targets, including nonzero default address spaces. Important symbols are `Field`, `Base`, derived `A` and `B`, and checks that ctors/dtors store `ptr addrspace(1)` GEPs from `_ZTV*` before/after field lifetime operations. Dependencies are object construction lowering, vptr initialization order, and target-specific `this` pointer address spaces (`addrspace(4)` on the SPIR-V case). Study note: the ordering is the main contract: base ctor first, then vptr store, then fields; reverse on destruction.

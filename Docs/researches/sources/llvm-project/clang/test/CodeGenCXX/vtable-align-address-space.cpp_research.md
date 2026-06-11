# Research: sources/llvm-project/clang/test/CodeGenCXX/vtable-align-address-space.cpp

Source group: `group-005796-cf5e6752faae`
Grouped report: `Docs/researches/groups/group-005796-cf5e6752faae_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/vtable-align-address-space.cpp`
Purpose: verify vtable, RTTI, and type-name object layout/alignment on AMDGPU where these globals live in addrspace(1). `A` provides a simple polymorphic class; checks ensure the vtable entries and `_ZTI1A` use address-space-qualified pointers with 8-byte alignment. Risk is ABI mismatch between function pointers in generic space and vtable storage space.

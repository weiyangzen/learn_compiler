# Research: sources/llvm-project/clang/test/CodeGenCXX/vtable-consteval-address-space.cpp

Source group: `group-005797-331e8e652085`
Grouped report: `Docs/researches/groups/group-005797-331e8e652085_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/vtable-consteval-address-space.cpp`
Purpose: verify that virtual `consteval` members are omitted from Itanium vtables in nonzero vtable address space targets (`amdgcn-amd-amdhsa`). Important symbols are classes `A`-`F`, globals forcing vtable materialization, and checks for `addrspace(1)` vtables plus `addrspacecast` of runtime-callable entries. Dependencies are C++20 `consteval`, Itanium ABI vtable layout, AMDGPU address-space lowering, and `FileCheck`. Risk/study note: the file distinguishes runtime-callable virtuals from `consteval` ones; any change in ABI treatment or address-space casting will alter slot count and emitted pointer forms.

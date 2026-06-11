# Research: sources/llvm-project/clang/test/CodeGenCXX/microsoft-abi-vtables-multiple-nonvirtual-inheritance-vdtors.cpp

Source group: `group-005790-547ca0dbd123`
Grouped report: `Docs/researches/groups/group-005790-547ca0dbd123_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/microsoft-abi-vtables-multiple-nonvirtual-inheritance-vdtors.cpp`
Purpose: tests vector-deleting-destructor entries and thunks in multiple nonvirtual inheritance, including implicit virtual dtors. Important symbols are classes `C`, `E`, `F`, `G`, their vftable dumps showing `[vector deleting]`, and the single thunk on right-base `B` subobjects. Integration role: verifies destructor slot population in vftables and the generation of right-base deleting-dtor thunks even when the left base lacks a virtual dtor; risk is mainly wrong slot ownership for implicit dtors, and study should compare explicit `C::~C()` with implicit `E/F` and derived `G`.
